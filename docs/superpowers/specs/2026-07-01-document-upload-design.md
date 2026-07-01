# Document Upload Design

## Scope

Implement document upload for PDF, Markdown, Word, Excel, and text files.

Files under 10MB use direct upload. Files over 10MB use initialized multipart upload. The client computes SHA-256 before upload so the server can prevent duplicates.

## API

### Direct Upload

`POST /api/documents/upload`

Multipart form fields:

- `file`
- `sha256`

Behavior:

- Validate extension and MIME type.
- Check completed document by `sha256`.
- If found, return existing document with `exists=true`.
- If not found, upload to MinIO final object path and insert document row.

### Initialize Multipart Upload

`POST /api/documents/uploads/init`

Body:

- `filename`
- `contentType`
- `size`
- `sha256`

Behavior:

- Reject unsupported type.
- If `size <= 10MB`, reject and require direct upload.
- Check completed document by `sha256`.
- If found, return existing document with `exists=true`.
- If not found, create upload session and return `uploadId`.

### Upload Part

`PUT /api/documents/uploads/{uploadId}/parts/{partNumber}`

Multipart form field:

- `file`

Behavior:

- Require active upload session.
- Store part in MinIO temporary path.
- Upsert part metadata by `uploadId + partNumber`.

### Complete Multipart Upload

`POST /api/documents/uploads/{uploadId}/complete`

Behavior:

- Require active upload session.
- Verify all parts are present.
- Compose temporary part objects into final MinIO object.
- Insert completed document row with unique `sha256`.
- Mark upload session completed.
- Remove temporary part objects after successful compose.

## Storage

MinIO paths:

- Final object: `documents/{sha256}/{filename}`
- Temporary part: `uploads/{uploadId}/{partNumber}`

Tables:

- `document`: id, filename, content_type, size, sha256, object_key, status, created_at
- `document_upload`: id, upload_id, filename, content_type, size, sha256, status, created_at, completed_at
- `document_upload_part`: id, upload_id, part_number, size, object_key, etag, created_at

Constraints:

- `document.sha256` unique for completed documents.
- `document_upload.upload_id` unique.
- `document_upload_part(upload_id, part_number)` unique.

## Validation

Allowed extensions:

- `pdf`
- `md`
- `markdown`
- `doc`
- `docx`
- `xls`
- `xlsx`
- `txt`

Allowed MIME types:

- `application/pdf`
- `text/markdown`
- `text/plain`
- `application/msword`
- `application/vnd.openxmlformats-officedocument.wordprocessingml.document`
- `application/vnd.ms-excel`
- `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`

## Errors

- Unsupported type: 400
- Direct upload over configured direct limit: 400
- Multipart init under or equal to direct limit: 400
- Missing upload session: 404
- Upload session not active: 409
- Missing parts on complete: 400
- Duplicate SHA-256 race on insert: return existing document

## Implementation Notes

Use Spring Boot multipart configuration with limits above the largest accepted part size. Use MinIO `putObject` for direct and part uploads. Use MinIO `composeObject` for completion. Use PostgreSQL transaction boundaries for metadata changes, with object cleanup after successful metadata updates where needed.

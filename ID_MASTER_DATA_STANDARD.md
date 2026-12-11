# ID Master ↔ USYEI Monitor data standard

This document is the integration contract for the two separate apps. USYEI Monitor remains the source of truth for student records and attendance. ID Master imports a profile package, lets an operator choose an ID-card template, and generates cards using the same QR payload described below.

## QR payload — version 1

```json
{
  "type": "USYEI_STUDENT",
  "v": 1,
  "org": "UPSHIFT_YEI",
  "id": "3333"
}
```

Rules:
- Preserve the exact key names and values for v1.
- `id` is the student's USYEI Monitor student ID.
- QR codes must not contain names, phone numbers, email addresses or profile photos.
- USYEI Monitor accepts both this JSON payload and legacy QR codes containing only the plain student ID.

## Student profile package — version 1

The package is a UTF-8 JSON file with this envelope:

```json
{
  "format": "USYEI_STUDENT_PACKAGE",
  "version": 1,
  "organization": "UPSHIFT_YEI",
  "exportedAt": "2026-12-11T12:00:00Z",
  "students": [
    {
      "id": "3333",
      "name": "Example Student",
      "program": "Youth Skills",
      "cohort": "2026",
      "phone": "",
      "email": "",
      "photoBase64": "",
      "active": true
    }
  ]
}
```

ID Master should:
- Validate the package `format`, `version` and `organization` before importing.
- Keep the student ID unchanged; do not create a second student identity.
- Preserve all profile fields when returning/exporting an updated package.
- Use `photoBase64` as JPEG image bytes encoded in Base64; it may be empty.
- Generate each card QR with the shared QR payload above.

## Offline behavior

A QR is a compact reference, not a full profile database. For offline scanning, the scanning phone must already have the corresponding student profile package imported or the student registered locally. Once imported, USYEI Monitor resolves the QR to the saved student record and photo without internet access. Do not claim that scanning alone transfers a photo between disconnected phones.

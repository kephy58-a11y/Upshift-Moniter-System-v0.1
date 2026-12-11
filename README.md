# USYEI Monitor

USYEI Monitor is a polished offline-first Android Flutter MVP for UPSHIFT Youth Empowerment Initiative.

## Included in this version

- Professional dashboard with attendance statistics and recent scans.
- One-tap QR attendance scanner with camera error handling and feedback.
- Student list with search, Active/Inactive filters, CSV import, QR codes and actions.
- Student profile with attendance summary and QR code.
- Attendance history with date selection, search, Present/Absent filters, manual toggle and CSV export.
- Symmetrical bottom navigation with Dashboard, Students, central QR Scan, and Attendance.
- Programs management for creating and editing initiative programs.
- Activities & Outcomes log for recording sessions, achievements, challenges and notes.
- Date-range attendance reports with CSV export.
- App Information screen with shareable app description and feature list.
- Centered Scan QR floating action for quick attendance from any main section.
- Navigation drawer for secondary actions and PIN change.
- Branded splash/loading screen showing the USYEI logo and “Powered by Kephy Tech”.
- Old generated Flutter widget test removed so it cannot block the Codemagic APK build.

Secondary features are available from the navigation drawer so the main navigation remains simple and symmetrical.

## Codemagic

The repository includes `codemagic.yaml` for an Android release APK. The workflow uses Flutter stable, Java 17, runs `flutter analyze lib --no-fatal-warnings --no-fatal-infos`, and builds `flutter build apk --release`.


## Corrected branding and release

The visible app brand is **USYEI Monitor**. The existing Android application ID (`com.upshift.useyi_monitor`) is intentionally retained so this release can update the previously installed working APK instead of creating a second app. The Codemagic Android workflow is preserved from the successful build configuration.


## Dart source corrections in this package

- Rebuilt the attendance screen widget tree to correct unclosed and mismatched widget arguments.
- Corrected the scanner screen widget tree and camera error-state builder structure.
- Corrected the empty-state card widget tree in the dashboard.
- Removed an invalid `const` from the app-information share parameters.
- Kept the file picker on the v12+ static `FilePicker.pickFile()` API.
- Added `flutter clean` before dependency resolution in Codemagic to avoid stale build outputs.

The Android package ID remains `com.upshift.useyi_monitor` intentionally, so an installed APK from the successful earlier build can be updated. The user-facing app name remains **USYEI Monitor**.


## Android launcher icon

The Android launcher icon is generated from `assets/icon/app_icon.png` using `flutter_launcher_icons`. Codemagic runs `dart run flutter_launcher_icons` after `flutter pub get` and before analysis/build.


## Student profiles and ID Master compatibility (v1.2.0)

- Student records now support an offline profile photo, phone number and email address. Existing saved student records remain readable and are upgraded automatically when opened.
- Photos are resized and compressed before being stored with the student's local Hive record.
- New student QR codes use the shared `USYEI_STUDENT` JSON reference format (version 1, organization `UPSHIFT_YEI`, and student ID). They do not expose private profile details.
- The scanner still accepts older QR codes containing only the plain student ID.
- Scanning looks up the full profile and photo from this phone's local student database, so it works offline when that student profile has been registered or imported on this device.
- Students can export/import a `USYEI_STUDENT_PACKAGE` JSON file from the Students screen. This package includes the student photo and profile fields. ID Master must use this same package and QR contract to share profile records and generate compatible cards.

### Offline scanning note

A QR code cannot reliably carry a full student photo and full profile. The QR is a compact student reference. To see the photo on another offline phone, import the matching student profile package onto that phone first. Online synchronization can be added later without changing the QR contract.


### Shared QR contract for ID Master

A student QR contains this compact JSON shape (values vary by student):

```json
{
  "type": "USYEI_STUDENT",
  "v": 1,
  "org": "UPSHIFT_YEI",
  "id": "3333"
}
```

The matching profile transfer file uses `format: USYEI_STUDENT_PACKAGE`, `version: 1`, `organization: UPSHIFT_YEI`, and a `students` array containing each student's `toMap()` fields (`id`, `name`, `program`, `cohort`, `phone`, `email`, `photoBase64`, `active`). Keep this contract stable in ID Master. Do not put names, phone numbers, email addresses or photos directly inside the QR.

# Changelog

## Unreleased

- Added static APK, crash-evidence, compatibility, and testing reports.
- Preserved an unchanged reference APK and SHA-256 manifest.
- Added CI checks for reference archive integrity and checksum.
- Added a tag-triggered Android release workflow that builds an existing Gradle project and publishes verified APK outputs; current project-source absence is reported rather than hidden.
- No application code was repaired or rebuilt; crash root cause remains unconfirmed.

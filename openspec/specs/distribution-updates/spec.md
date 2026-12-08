# distribution-updates Specification

## Purpose

Defines the supported desktop distributions, versioned release artifacts, and user-visible release discovery behavior for Windows and Ubuntu.

## Requirements

### Requirement: Supported desktop platforms
The application SHALL officially support Windows 10 and 11 on x64 and Ubuntu 22.04 and 24.04 on x64; other Linux distributions SHALL NOT be represented as officially supported.

#### Scenario: User reviews platform support
- **WHEN** platform support is presented in product information
- **THEN** Windows 10/11 x64 and Ubuntu 22.04/24.04 x64 SHALL be identified as supported while other Linux distributions remain explicitly outside official support

### Requirement: Windows distribution
The Windows release SHALL be distributed as a versioned x64 ZIP containing the runnable application bundle and product documentation, with an accompanying SHA-256 checksum.

#### Scenario: Windows release assets are downloaded
- **WHEN** a user obtains a Windows release
- **THEN** the ZIP and its checksum SHALL be available together under the same release version

### Requirement: Ubuntu distribution
The Ubuntu release SHALL be distributed as a versioned amd64 DEB package that installs the application, launcher, desktop entry, icon, documentation, and program-local writable data directory, with an accompanying SHA-256 checksum.

#### Scenario: User installs the Ubuntu package
- **WHEN** the user installs the DEB on a supported Ubuntu system
- **THEN** the application SHALL be launchable as `passivewubi` and its program-local data directory SHALL be writable

### Requirement: Unified GitHub release
Each published version SHALL provide Windows and Ubuntu assets and checksums in one GitHub Release whose tag, application version, package filenames, and displayed current version agree.

#### Scenario: Release is published
- **WHEN** a version is published
- **THEN** the Release SHALL contain the Windows ZIP, Windows checksum, Ubuntu DEB, and Ubuntu checksum for that same version

#### Scenario: Version sources disagree
- **WHEN** packaging or application version information does not match the release tag
- **THEN** the release SHALL be considered incomplete and SHALL NOT be presented as a valid synchronized release

### Requirement: Release update check
The application SHALL support manual and optional startup checks against the project's public GitHub release information and SHALL compare major, minor, and patch versions. Manual checks SHALL report current, latest, up-to-date, and network-failure outcomes; startup checks SHALL record their result in the local log. Neither check SHALL silently change the installed application.

#### Scenario: User checks manually
- **WHEN** the user requests an update check and a newer release is available
- **THEN** the application SHALL report the newer version and provide access to the release page

#### Scenario: Automatic check is enabled
- **WHEN** the application starts with automatic update checking enabled
- **THEN** it SHALL perform the release lookup, record the result locally, and not install or replace the application

#### Scenario: Network lookup fails
- **WHEN** GitHub release information cannot be retrieved
- **THEN** the application SHALL report an update-check failure while remaining operational

### Requirement: Release access
The application SHALL provide a direct user action to open the project's GitHub repository and latest release page in the system's external browser.

#### Scenario: User opens release information
- **WHEN** the user chooses the repository or release action
- **THEN** the corresponding GitHub page SHALL open externally

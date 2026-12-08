# storage-diagnostics Specification

## Purpose

Keeps application-owned settings and diagnostic logs predictable and local, while giving users direct access to the information needed to operate and troubleshoot the application.

## Requirements

### Requirement: Program-local runtime data
The application SHALL store ordinary settings and run logs under a `PassiveWubiData` directory adjacent to the installed executable, and SHALL NOT use AppData, XDG data/config directories, or the home directory as fallbacks for those runtime files.

#### Scenario: Application starts with a writable program directory
- **WHEN** the program directory permits writes
- **THEN** settings and logs SHALL be created beneath its `PassiveWubiData` directory

#### Scenario: Program directory is not writable
- **WHEN** the application cannot create or write its program-local data directory
- **THEN** startup SHALL fail with an explicit requirement for a writable program directory instead of writing elsewhere

### Requirement: Settings persistence
The application SHALL persist supported user settings and restore them on later launches, and numeric opacity and scale values SHALL be constrained to their supported ranges.

#### Scenario: User restarts after changing settings
- **WHEN** the application starts after settings were saved
- **THEN** the supported saved values SHALL be restored

#### Scenario: Saved opacity or scale is outside its range
- **WHEN** settings contain an out-of-range opacity or scale value
- **THEN** the value SHALL be normalized into the supported range before use

### Requirement: Date-based run logs
The application SHALL write timestamped informational and error entries to a date-specific log file and SHALL expose actions to open today's log and the log directory.

#### Scenario: User opens diagnostics
- **WHEN** the user chooses to open today's log or the log directory
- **THEN** the operating system's default file browser SHALL open the corresponding program-local path

### Requirement: About information
The About surface SHALL identify the application, its technology and platform support, its current version, its local data location, its open-source license, its repository, and the required acknowledgments for Wang Yongmin, DeepSeek V4 Flash, and ChatGPT Codex.

#### Scenario: User reviews About information
- **WHEN** the user opens About
- **THEN** the application identity, version, platform, storage, license, repository, update, log, and acknowledgment information SHALL be available

### Requirement: Local-only user activity privacy
The application SHALL NOT upload practice input, practice results, keyboard usage records, or runtime logs, and its only routine network activity SHALL be lookup of the project's public GitHub release information or user-initiated external navigation.

#### Scenario: Practice is used offline
- **WHEN** the user completes practice without requesting update or repository actions
- **THEN** practice input and results SHALL remain local and SHALL NOT be transmitted

### Requirement: Startup integration exception
The application MAY write an operating-system login startup entry outside `PassiveWubiData` solely to implement the user's explicit login-startup choice; this entry SHALL be limited to the supported Windows or Ubuntu startup mechanism.

#### Scenario: User enables startup integration
- **WHEN** the user opts into automatic startup
- **THEN** only the platform startup registration required for that choice MAY exist outside the program-local data directory

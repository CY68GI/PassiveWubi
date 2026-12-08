# wubi-content Specification

## Purpose

Defines the supported Wubi editions and the versioned learning content that supplies both the passive keyboard and active practice experiences.

## Requirements

### Requirement: Supported Wubi editions
The system SHALL offer 86, 98, and New Century Wubi editions and SHALL use the selected edition for keyboard and practice content.

#### Scenario: User changes the Wubi edition
- **WHEN** the user selects another supported Wubi edition
- **THEN** the learning keyboard and current practice content use that edition's data

#### Scenario: Stored edition is unavailable
- **WHEN** a persisted edition cannot be recognized
- **THEN** the system SHALL fall back to 86 edition content

### Requirement: Root-table content
The system SHALL provide root characters grouped by their 26-key QWERTY positions for each supported edition, and the passive keyboard SHALL use root content rather than mnemonic sentences.

#### Scenario: Root content is rendered by key
- **WHEN** the keyboard displays an edition
- **THEN** each key SHALL present the roots associated with that key and edition

#### Scenario: A key has no root entries
- **WHEN** no roots are available for a Wubi key
- **THEN** the keyboard SHALL display the key's Wubi key name as a fallback

### Requirement: Practice category coverage
Each supported edition SHALL provide content for key names, roots, forming roots, common characters, level-one through level-three short codes, identification characters, difficult characters, mnemonics, and two-, three-, and four-character phrases.

#### Scenario: User selects any practice category
- **WHEN** the user selects a supported practice category for an edition
- **THEN** the system SHALL supply that edition's corresponding practice items

### Requirement: Baseline content coverage
Every edition SHALL contain at least 25 key names, 100 root entries, 100 forming roots, 260 common characters, 25 level-one codes, 100 level-two codes, 100 level-three codes, 26 identification items, 28 difficult characters, 25 mnemonics, and 60 items for each phrase length.

#### Scenario: Edition data is validated
- **WHEN** baseline edition content is loaded for verification
- **THEN** every category SHALL meet its minimum coverage threshold

### Requirement: Answerable content integrity
Every practice item exposed to users SHALL contain a non-empty prompt and answer code, and every mnemonic SHALL contain a non-empty key and text.

#### Scenario: Content contains incomplete records
- **WHEN** content loaders encounter a practice record without a prompt or code
- **THEN** the incomplete record SHALL be excluded from exercises

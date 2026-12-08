# learning-keyboard Specification

## Purpose

Provides a persistent, low-distraction root-table keyboard that keeps the selected Wubi edition visible while the user works.

## Requirements

### Requirement: Independent always-on-top keyboard
The learning keyboard SHALL be an independent desktop window that is always on top and can remain visible simultaneously with the non-topmost main window.

#### Scenario: Main window and keyboard are visible together
- **WHEN** the user shows both surfaces
- **THEN** the keyboard SHALL remain above other windows while the main window remains non-topmost

### Requirement: Physical keyboard layout
The learning keyboard SHALL present 26 keys in the physical QWERTY rows and SHALL include the Z learning-key position.

#### Scenario: Keyboard rows are rendered
- **WHEN** the keyboard is visible
- **THEN** it SHALL display Q through P, A through L, and Z through M in their standard physical order

### Requirement: Key learning content
Each Wubi key SHALL display its letter, Wubi key name, and edition root content; level-one short-code labels SHALL appear when enabled, and Z SHALL be identified as the learning key without a short-code label.

#### Scenario: Short codes are enabled
- **WHEN** the user enables level-one short-code labels
- **THEN** supported keys SHALL show their short-code character

#### Scenario: Root table is disabled
- **WHEN** the user disables the root table
- **THEN** the keyboard SHALL continue to show key identity and optional short-code information without root text

### Requirement: Passive highlighting
When passive highlighting is enabled, the keyboard SHALL advance a subtle highlight to the next key at a five-second interval and repeat cyclically across all displayed keys.

#### Scenario: Passive mode is enabled
- **WHEN** the keyboard remains visible for five seconds
- **THEN** the highlighted key SHALL advance to the next key

#### Scenario: Passive mode is disabled
- **WHEN** the user disables passive highlighting
- **THEN** the keyboard SHALL remain static without advancing the highlight

### Requirement: Adjustable presentation
The keyboard SHALL support opacity from 25 through 100 percent and overall scale from 60 through 145 percent without introducing extra transparent window shadows or opaque bands above or below the keyboard content.

#### Scenario: User adjusts keyboard appearance
- **WHEN** the user changes opacity or scale
- **THEN** the visible keyboard SHALL update and preserve the content without additional window shadow artifacts

### Requirement: Movable and persistent position
The keyboard SHALL be movable by its top area, SHALL persist its final position, and SHALL use a visible default placement when no valid position exists.

#### Scenario: User moves the keyboard
- **WHEN** the user drags the keyboard and releases it
- **THEN** the new position SHALL be retained for later keyboard sessions

#### Scenario: No stored position exists
- **WHEN** the keyboard opens without a valid saved coordinate
- **THEN** it SHALL appear at its default bottom-center placement

### Requirement: Non-destructive visibility control
Hiding or closing the learning keyboard SHALL hide only that surface and SHALL NOT exit the application or make the keyboard unrecoverable from the main interface or tray.

#### Scenario: User hides the keyboard
- **WHEN** the user hides the keyboard from the main interface, tray, or keyboard control
- **THEN** the application SHALL remain running and the keyboard SHALL remain available to be shown again

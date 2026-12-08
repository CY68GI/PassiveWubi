# practice Specification

## Purpose

Provides active Wubi learning through timed text entry and structured exercises over the selected edition's mnemonic, root, character, and phrase content.

## Requirements

### Requirement: Practice modes
The practice experience SHALL provide a speed-test mode and a key-based practice mode, with key-based practice covering mnemonics, roots, character splitting, and phrases.

#### Scenario: User opens practice
- **WHEN** the user enters the practice area
- **THEN** both speed testing and key-based practice SHALL be available

### Requirement: Speed-test sources and duration
The speed test SHALL accept either an included article or user-provided text and SHALL allow durations from 1 through 50 minutes; an invalid duration SHALL resolve to three minutes.

#### Scenario: User starts with a built-in article
- **WHEN** the user selects an included article and a valid duration
- **THEN** the test SHALL begin with that article and duration

#### Scenario: User provides empty custom text
- **WHEN** the user attempts to start with empty custom text
- **THEN** the system SHALL not start the test and SHALL indicate that test text is required

### Requirement: Speed-test completion and results
The speed test SHALL end when its timer expires, when the user ends it, or when the entered text reaches the target text length; it SHALL report correctly typed characters, entered characters, accuracy, and characters per minute based on correct characters and elapsed time.

#### Scenario: Test reaches completion
- **WHEN** one supported completion condition occurs
- **THEN** the system SHALL display final speed, accuracy, and entered-character totals

#### Scenario: User types without errors
- **WHEN** the entered text exactly matches the target
- **THEN** reported accuracy SHALL be 100 percent for the entered text

### Requirement: Character exercise categories
Character-splitting practice SHALL provide forming-root, key-name, common-character, level-one, level-two, level-three, identification-character, and difficult-character categories.

#### Scenario: User chooses a character category
- **WHEN** the user selects any supported character category
- **THEN** the practice session SHALL use the selected edition's content for that category

### Requirement: Phrase exercise categories
Phrase practice SHALL provide two-character, three-character, four-character, mixed, and shuffled mixed categories.

#### Scenario: User chooses mixed phrases
- **WHEN** the user selects mixed phrase practice
- **THEN** the session SHALL include phrase items from all supported phrase lengths

#### Scenario: User chooses shuffled mixed phrases
- **WHEN** the user starts shuffled mixed phrase practice
- **THEN** the combined phrase set SHALL be randomized

### Requirement: Version-following exercises
All key-based exercises SHALL use the currently selected Wubi edition and SHALL rebuild their active question set when the edition, exercise type, or exercise category changes.

#### Scenario: Edition changes during practice
- **WHEN** the user changes the active Wubi edition
- **THEN** subsequent questions SHALL come from the newly selected edition

### Requirement: Answer evaluation
Answer evaluation SHALL trim surrounding whitespace, ignore letter case, require an exact remaining match, and provide the expected answer after submission.

#### Scenario: User submits a case-varied correct answer
- **WHEN** the user submits the expected Wubi code with different letter case
- **THEN** the answer SHALL be accepted as correct

#### Scenario: User submits an incorrect answer
- **WHEN** the entered code differs from the expected code after normalization
- **THEN** the answer SHALL be marked incorrect and the expected code SHALL be shown

### Requirement: Session progress
The active practice session SHALL track attempted answers and correct answers, report accuracy, advance to the next question, and reshuffle and restart at the beginning after reaching the end of the current set.

#### Scenario: User completes the current question set
- **WHEN** the user advances past the final question
- **THEN** the session SHALL return to its first position with a reshuffled item order

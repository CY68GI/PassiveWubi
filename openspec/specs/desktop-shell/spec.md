# desktop-shell Specification

## Purpose

Coordinates the desktop application's main interface, learning keyboard, tray controls, single-instance behavior, and optional login startup integration.

## Requirements

### Requirement: Non-topmost main interface
The main interface SHALL open as a normal desktop window and SHALL NOT remain always on top.

#### Scenario: User activates the main interface
- **WHEN** the user opens or restores the main interface
- **THEN** other applications SHALL be able to appear above it while the learning keyboard retains its own topmost behavior

### Requirement: Primary navigation
The main interface SHALL provide access to keyboard-and-learning settings, practice, About information, and the changelog.

#### Scenario: User navigates sections
- **WHEN** the user selects any primary navigation item
- **THEN** the corresponding settings, practice, About, or changelog content SHALL be displayed

### Requirement: Theme selection
The main interface SHALL support a unified dark theme and light theme and SHALL allow the user to switch between them.

#### Scenario: User switches theme
- **WHEN** the user chooses the alternate theme
- **THEN** the main interface SHALL update consistently to the selected appearance

### Requirement: Tray residency and control
The application SHALL provide a system tray presence with actions to open the main interface, show or hide the learning keyboard, and exit the application.

#### Scenario: Main interface is closed
- **WHEN** the user closes the main interface
- **THEN** the application SHALL remain running in the tray and SHALL NOT terminate

#### Scenario: User chooses tray exit
- **WHEN** the user selects the tray exit action
- **THEN** the application SHALL perform its normal shutdown and terminate

### Requirement: Keyboard lifecycle ownership
The main application SHALL own the learning-keyboard lifecycle, coordinate its readiness, show or hide it on request, and receive its position and control commands.

#### Scenario: User requests the keyboard
- **WHEN** the keyboard is hidden and the user requests it from the main interface or tray
- **THEN** the main application SHALL show the existing keyboard or create it if necessary

#### Scenario: Keyboard requests the main interface
- **WHEN** the user chooses the keyboard's settings action
- **THEN** the main interface SHALL be shown and focused

### Requirement: Single running instance
The application SHALL prevent multiple independent main instances and SHALL activate the existing main interface when the user launches the application again.

#### Scenario: User launches a second instance
- **WHEN** an instance is already running
- **THEN** the existing main interface SHALL be displayed and the second launcher SHALL exit

### Requirement: Optional login startup
The application SHALL allow the user to enable or disable automatic startup after system login and SHALL reflect the operating-system startup integration state.

#### Scenario: User enables login startup
- **WHEN** the user enables login startup
- **THEN** the current user's supported Windows or Ubuntu startup mechanism SHALL launch the application at the next login

#### Scenario: User disables login startup
- **WHEN** the user disables login startup
- **THEN** the current user's startup entry SHALL be removed

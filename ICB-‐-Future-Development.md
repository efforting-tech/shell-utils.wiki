# Development Notes for `icb` Enhancements

> [!NOTE]
> Written by ChatGPT - not properly checked yet

## Current State

`icb` is a terminal tool that allows interactive marking of lines (with ANSI color preservation) piped from command-line search tools. It manages navigation, selection, and clean terminal behavior manually, without heavy dependencies.

## Planned Major Features

### 1. Live Filtering
- Allow typing a substring or regex to filter visible lines.
- Preserve full list and check states internally.
- Mode toggled with `/`, cleared with ESC.
- Filter dynamically updates the visible set without rerunning the search pipeline.

### 2. Field Extraction
- Extract fields based on:
  - ANSI SGR colored regions,
  - CSV format (comma or tab delimited),
  - Regex capture groups.
- Associate extracted fields with each original line.

### 3. Spreadsheet View
- Ability to switch between:
  - Raw line view (current default).
  - Structured spreadsheet/grid view.
- Each extracted field appears in its own column.
- Columns aligned cleanly.
- Scroll horizontally if needed.

### 4. Status Bar
- Fixed bottom line.
- Shows current mode (raw view, spreadsheet view, filtering active, etc.).
- Simple help prompts (e.g., `Alt+→` to switch view).
- Temporary status messages possible (e.g., after a sort or filter action).

### 5. View Switching
- Switch between views using key bindings:
  - `Alt+Right` to next view.
  - `Alt+Left` to previous view.


## Technical Improvements and Considerations

### Signal Handling
- Respond to `SIGWINCH` (Window Change signal) to:
  - Detect when terminal is resized.
  - Rerender the screen accordingly.
- Requires registering a signal handler.

### State Persistence
- Load/save session state from a file.
- Save:
  - Checkboxes state,
  - Cursor position,
  - View mode (raw/spreadsheet),
  - Active filter (if any).
- Allows continuing work across sessions.

### Keyboard Handling
- Improve key sequence handling to support:
  - Alt+key detection cleanly,
  - Partial sequence matching with timeout (for pure ESC key handling).
- Possibly switch to epoll/poll model for more precise timeout management.

### UI Enhancements
- Highlight current column in spreadsheet view.
- Optional case-insensitive filtering toggle.
- Sort by extracted field.
- Mark rows as "important" or "flagged" with a secondary indicator.


## Summary
These planned developments will transition `icb` from a simple interactive highlighter into a lightweight, terminal-native, structured data viewer and triage tool. Every feature builds incrementally, keeping the system disciplined, portable, and minimalistic while substantially expanding its power and flexibility.


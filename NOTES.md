# Notes

## UI

- `board.js` — Renders the main board, applying the active folder, search, tag and sort filters before laying out the note cards in a grid.
- `composer.js` — Builds the inline draft card used to compose new notes, autosaving its contents into the active folder.
- `drag.js` — Installs a single delegated pointer controller on the board that distinguishes clicks from drags and handles both note reordering and dropping notes onto folders.
- `icons.js` — Defines the inline SVG icon set and provides helpers to render an icon or an icon button.
- `modal.js` — Provides generic modal dialogs, including confirm and prompt variants, plus a function to close the active modal.
- `note.js` — Renders a single note card with its markdown content, checklist toggles, folder label, reminder and archive/restore/delete actions.
- `sidebar.js` — Renders the folder sidebar with note counts and lets users create, rename, delete and select folders.
- `toast.js` — Shows transient, de-duplicated toast messages with an optional action button such as undo.
- `toolbar.js` — Renders the top toolbar with search, undo/redo, theme switching, backup import/export, encryption and reminder controls, and the shortcuts help dialog.

## Features

- `backup.js` — Exports all notes, trash, folders and settings to a JSON file and imports such backups, upgrading older-schema data and either merging or replacing the current state.
- `checklist.js` — Toggles the checked state of the nth `[ ]`/`[x]` checklist item within a note's text.
- `encryption.js` — Implements password-based note encryption using a PBKDF2-derived Web Crypto key, with unlock, lock, encrypt, decrypt and password verification helpers.
- `markdown.js` — Converts a note's lightweight markdown, including inline formatting, links, tags, lists and checklists, into sanitized HTML.
- `noteType.js` — Infers whether a note is plain, checklist, code or link content and derives related metadata such as titles, link labels, code language and checklist stats.
- `reminders.js` — Requests notification permission and runs a periodic timer that fires browser notifications for notes whose due time has passed.
- `search.js` — Filters notes by search text and tag, sorts them by the chosen order, and collects the set of unique tags.
- `shortcuts.js` — Installs global keyboard shortcuts for undo/redo, composing, searching, theme switching, opening, pinning, deleting and navigating between note cards.

## Utilities

- `debounce.js` — Wraps a function so it only runs after calls stop for a given delay, with a `cancel` method to drop a pending call.
- `dom.js` — Provides an `el` helper that creates DOM elements from tag, props and children, plus a `clear` helper that removes all child nodes.
- `sanitize.js` — Escapes HTML special characters and restricts URLs to safe schemes (http, https, mailto, anchors and relative paths).
- `uuid.js` — Generates a v4 UUID using `crypto.randomUUID` when available, falling back to random bytes from `getRandomValues`.

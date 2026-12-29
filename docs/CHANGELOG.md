# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [1.2.0] - 2026-10-13

### Added
- **Real-time summary bar counts:** Backend now emits an incremental `counts` SSE event after every individual order outcome (paid, already paid, not found, error), so the summary bar updates live as each order is processed — not only at completion.
- **Dark / Light theme switcher:** A fixed pill button (top-right corner, `position:fixed`) toggles between dark and light mode. Preference is persisted to `localStorage` and applied before first paint to prevent flash of unstyled content (FOUC).

### Changed
- All previously hardcoded dark-only colours in `templates/index.html` (log console background, timestamp colour, table row borders, file-preview borders, pending badge) migrated to CSS custom properties (`--log-bg`, `--log-ts`, `--log-muted-c`, `--row-border`, `--row-hover`, `--bg-glow`).
- Full `html[data-theme="light"]` CSS variable override block added, providing a purple-tinted light palette across every UI surface.
- Log text colours overridden per-theme for light mode (info → indigo, success → emerald, warning → amber, error → red).

## [1.1.0] - 2026-08-18

### Added
- Interactive Web UI dashboard (`templates/index.html`) with drag-and-drop file upload.
- Flask backend (`app.py`) to manage API endpoints and web server.
- Real-time logging streaming via Server-Sent Events (SSE).
- Support for concurrent/background file processing with queue management.

## [1.0.0] - 2026-08-17
- Initial codebase release.
- Core script `mark_as_paid.py` to process Excel invoices and mark orders as paid.
- Utility script `find_order.py` to search orders.
- Connection test script `test_shopify.py`.
- Full project documentation suite and `AGENTS.md` contract.

# UI Component Architecture

## User Interface Status
This project now features a Flask-powered graphical user interface (GUI) for ease of use.

## Web Dashboard (`templates/index.html`)
The main interface is a single-page HTML application structured with custom CSS and vanilla JavaScript.

### Core Components
1. **Upload Zone:** A drag-and-drop area for users to easily upload `.xlsx` invoice files. It supports clicking to browse files as well.
2. **File Previews:** Once uploaded, files are parsed and displayed as cards showing the filename, number of orders, and a toggleable preview table showing the first 50 rows of data to verify extraction.
3. **Processing Summary Bar:** A metrics bar that updates **in real-time per order** (driven by incremental `counts` SSE events) to show running counts for:
   - **Marked Paid:** Successfully updated orders.
   - **Already Paid:** Orders that were already marked as paid.
   - **Not Found:** Orders that couldn't be located in Shopify.
   - **Errors:** Orders that encountered an error during update.
4. **Real-Time Log Console:** A terminal-like display area (`div#log-console`) that streams live updates from the Flask server via Server-Sent Events (SSE). It logs each step (authentication, querying, updating) with colour-coded entries (success, error, warning, muted).
5. **Theme Switcher:** A fixed pill button anchored to the top-right corner of the viewport (`position:fixed; top:18px; right:24px`). Toggles between dark and light mode by setting `data-theme="light"` on the `<html>` element. Preference persists via `localStorage`. An inline `<script>` in `<head>` applies the saved theme before first paint to prevent FOUC.

## Legacy Terminal Output
The original CLI interface remains available. It outputs standard logs detailing script progress (authentication, processing orders, summary) when invoked directly via `python mark_as_paid.py`.

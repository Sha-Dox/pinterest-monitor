# Pinterest Monitor - Copilot Instructions

## Project Overview

Pinterest Monitor is a real-time OSINT tool for tracking Pinterest boards and user activity. It scrapes Pinterest board pages to monitor pin count changes over time, providing a web dashboard for visualization and management.

### Core Components

- **monitor.py**: Pinterest scraper using regex patterns to extract pin counts and board metadata from HTML
- **database.py**: SQLite database layer with context manager pattern (`get_db()`)
- **scheduler.py**: APScheduler-based background monitoring (default: every 15 minutes)
- **app.py**: Flask REST API + web UI server
- **config.py**: Configuration loader with defaults + optional `config.ini` overrides

## Running & Testing

### Start the application
```bash
python app.py
# or
./start.sh
```
Access at http://localhost:5001

### Manual check trigger
```bash
curl -X POST http://localhost:5001/api/check-now
```

### Reset database
```bash
python reset_db.py
```

## Architecture Patterns

### Database Context Manager
All database operations use the `get_db()` context manager which handles:
- Connection lifecycle (open/close)
- Automatic commits on success
- Rollback on exceptions
- Row factory set to `sqlite3.Row` for dict-like access

Example:
```python
with get_db() as conn:
    cursor = conn.cursor()
    cursor.execute(...)
    # Auto-commit on success, rollback on exception
```

### Configuration System
- Defaults defined in `config.py` (`DEFAULT_CONFIG` dict)
- Override with `config.ini` (copy from `config.example.ini`)
- Access via global `config` instance: `config.get_int('server', 'port')`
- Fallback to defaults if config file missing

### Scraping Strategy
Pinterest doesn't provide a public API, so the monitor:
1. Fetches board URLs with requests.Session
2. Uses regex patterns to extract JSON data embedded in HTML:
   - Pin count: `"pin_count":(\d+)`
   - Board name: `"board"[^}]*"name":"([^"]+)"`
   - Username: `"username":"([^"]+)"`
3. Respects rate limits with configurable `request_delay`
4. Tries multiple Pinterest domains (pinterest.com, tr.pinterest.com) for user lookups
5. Email onboarding (`/api/add-email`) resolves username from email local-part (alphanumeric-only) before profile lookup

### URL Normalization
Board URLs are normalized to format: `https://domain.com/username/board/`
- Always HTTPS
- Trailing slash enforced
- Handles various input formats (with/without protocol, trailing slash)

## Database Schema

### Key Tables
- **boards**: Monitored boards with current pin count and last check times
- **pin_history**: Time-series data for pin count changes
- **users**: User profiles tracked (optional, for grouping boards)

### Important Fields
- `last_pin_time`: Updated only when pin count increases (indicates new activity)
- `last_checked`: Updated on every check regardless of changes
- Foreign keys use `ON DELETE CASCADE` (deleting board deletes its history)

### Indexes
- `idx_board_id` on pin_history
- `idx_checked_at` on pin_history
- `idx_board_username` on boards

## API Conventions

### Response Format
All endpoints return JSON with `success` boolean:
```python
{'success': True, 'data': {...}}
{'success': False, 'error': 'message'}
```

### Duplicate Prevention
- Before adding boards, check with `board_exists(url)` 
- Returns 400 error if board already monitored
- When adding user boards in bulk, skipped boards are tracked separately
- `/api/add-email` and `/api/add-user` both flow through `add_user_and_boards()`

### Activity Tracking
When pin count increases:
1. Update `boards.last_pin_time`
2. Add username to `users_with_activity` set
3. Call `update_user_activity(username)` after check completes

## Key Configuration Options

```ini
[monitoring]
check_interval = 15  # minutes between automatic checks
max_boards_per_check = 100

[server]
port = 5001
host = 0.0.0.0  # Listen on all interfaces
debug = false   # Set true for Flask debug mode

[scraping]
request_delay = 0.5  # seconds between requests
user_agent = ...     # Browser UA string
```

## Common Tasks

### Add a new API endpoint
1. Add route decorator to function in `app.py`
2. Follow naming pattern: `api_<action>_<resource>`
3. Use `request.json` for POST data, `request.args` for query params
4. Return `jsonify({'success': bool, ...})`
5. Add appropriate HTTP status codes for errors (400, 404, 500)

### Add a database operation
1. Define function in `database.py`
2. Use `with get_db() as conn:` pattern
3. Return dict/list of dicts (rows are already dict-like via Row factory)
4. Return `None` or `False` for not-found cases
5. Handle `sqlite3.IntegrityError` for uniqueness violations

### Modify scraping logic
- All scraping is in `monitor.py` `PinterestMonitor` class
- Use `self.session` for requests (maintains headers/cookies)
- Add `time.sleep(self.request_delay)` between requests
- Pinterest HTML structure changes frequently; regex patterns may need updates
- Test with multiple Pinterest domains if one fails
- Email onboarding logic is in `get_user_info_by_email()` and should stay dependency-light (no browser automation)

## Installation

```bash
# From source
pip install -r requirements.txt
cp config.example.ini config.ini

# As package
pip install git+https://github.com/Sha-Dox/pinterest-monitor.git
```

## Troubleshooting

### Scraping fails
- Pinterest's HTML structure may have changed (update regex in `monitor.py`)
- Try different domain in `PinterestMonitor.get_user_boards()`
- Check user agent is recent

### Scheduler not running
- Scheduler starts automatically in `app.py` module-level code
- Use `use_reloader=False` in `app.run()` to prevent double-start
- Check logs for APScheduler errors

### Database locked
- SQLite doesn't handle high concurrency well
- Context manager should prevent most issues
- Consider migration to PostgreSQL for production if needed

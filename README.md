# timesheet-invoice-scripts
Two Bash shell scripts to log hours to a project log and sum (or rotate) project logs for invoicing. Log files live in your home directory (e.g. `~/default.log`, `~/myproject.log`).

## Usage

### log — log hours
Appends a dated hours entry to a log file. Use **-d** to add a line-item description; everything after **-d** is the description.

```bash
./log <hours> [logname] [-d description...]
```

- **hours** (required) — Number of hours to log (e.g. `8`, `2.5`).
- **logname** (optional) — Log name without `.log`. Default is `default` (writes to `~/default.log`).
- **-d** (optional) — Line-item description; all following arguments form the description text.

**Examples:**
```bash
./log 8                           # Append "[Fri, Mar 13, 2025] 8" to ~/default.log
./log 6 myproject                 # Append to ~/myproject.log
./log 8 -d worked on API          # Append with description to ~/default.log
./log 4 myproject -d code review  # Append with description to ~/myproject.log
```

### sum — sum hours in a log
Sums hours from a log file. Always prints the date range and total. Use **-d** to also list each line (hours and description). Use **-r** to rotate (archive) the log after output.

```bash
./sum [logname] [-d] [-r]
```

- **logname** (optional) — Log name without `.log`. Default is `default` (reads `~/default.log`).
- **-d** (optional) — Also list each line (hours and description); without **-d**, only date range and total are shown.
- **-r** (optional) — Rotate the log: archive it as `yyyy-mm-dd-<logname>.log` in your home directory, then show the usual sum output and a “Log file rotated: …” message. The active log is removed so the next `./log` run creates a new log file.

**Examples:**
```bash
./sum                      # Date range and total from ~/default.log
./sum myproject            # Date range and total from ~/myproject.log
./sum myproject -d         # Date range, each line (hours + description), then total
./sum myproject -r         # Normal output, then rotate to e.g. ~/2025-03-13-myproject.log
./sum myproject -d -r      # Detailed output, then rotate
```

# DEVONthink Integration

This page covers how RAP Importer gets documents into DEVONthink, including OCR and smart rules. There are two interchangeable importers: the **MCP importer** (the default), which talks to the DEVONthink MCP server bundled with DEVONthink 4.4+, and the original **AppleScript importer**, kept as a fallback.

## Overview

DEVONthink is a document management application for macOS. RAP Importer uses AppleScript to:

1. Import files into specific databases and groups
2. Apply OCR to scanned documents
3. Trigger smart rules for further processing

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  RAP Importer   │────►│   AppleScript    │────►│   DEVONthink    │
│                 │     │                  │     │                 │
│  • File path    │     │  • Parse path    │     │  • OCR import   │
│  • Relative path│     │  • Find database │     │  • Create group │
│                 │     │  • Create groups │     │  • Smart rules  │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

## DEVONthink Basics

### Bundle ID

DEVONthink uses bundle ID `DNtp` for AppleScript:

```applescript
tell application id "DNtp"
    -- commands here
end tell
```

### Databases

Databases are top-level containers:

```applescript
tell application id "DNtp"
    -- Get all databases
    set allDBs to databases

    -- Get database by name
    set theDB to database "Research"

    -- Get database properties
    set dbName to name of theDB
    set dbPath to path of theDB
end tell
```

### Groups

Groups are folders within databases:

```applescript
tell application id "DNtp"
    set theDB to database "Research"

    -- Get root groups
    set rootGroups to root of theDB

    -- Create nested groups (creates intermediates)
    set destGroup to create location "Papers/2024/January" in theDB
end tell
```

### Records

Records are documents within groups:

```applescript
tell application id "DNtp"
    -- Import file
    set theRecord to import "/path/to/file.pdf" to someGroup

    -- Get record properties
    set recName to name of theRecord
    set recPath to path of theRecord
end tell
```

## The MCP Importer

`scripts/devonthink_importer.py` imports through the **DEVONthink MCP server** that ships inside DEVONthink.app. It takes the same arguments as the AppleScript, so the two are drop-in replacements for each other.

### Choosing an Importer

Both importers have an entry in `config/config.json`. **Enable exactly one:**

| Entry | Type | Default |
|-------|------|---------|
| `DEVONthink Import (MCP)` | `python` | `enabled: true` |
| `DEVONthink Import` | `applescript` | `enabled: false` (fallback) |

To switch, flip both `enabled` flags and restart the importer. The configuration is read once at startup.

> **Never enable both.** Pipeline scripts run one after another on the same file, so both importers would process every PDF. The second finds the first's record by hash and replicates it, leaving a stray replica in the destination group each time.

### How It Connects

The importer starts the MCP server with `--stdio` for each file and speaks JSON-RPC to it over the pipe — the same way Claude Code connects. That takes about 30 ms, needs no credentials, and works whether or not the server's HTTP mode is switched on.

| Option | Effect |
|--------|--------|
| `--transport http` | Use the server's HTTP mode on `localhost:8420` instead. Needs the bearer token from DEVONthink's **AI ▸ MCP** settings, read automatically (or set `DEVONTHINK_MCP_TOKEN`). The token is enforced even when the settings say authentication is not required. |
| `--no-enrich` | Skip bibliographic enrichment |
| `--enrich-rename` | Let enrichment rename records to the paper or book title |

Add options after the positional arguments in the entry's `args`.

### What It Does

```
hash source file ─► search by sourcehash ─┬─ found ──► verify it is the same document
                                          │              ├─ yes ─► replicate into this group
                                          │              └─ no ──► FAIL (file stays put)
                                          └─ new ────► import ─► stamp sourcehash
                                                        ─► OCR (if needed) ─► trash the pre-OCR copy
                                                        ─► enrich ─► verify searchable
```

- **OCR decision** is unchanged from the AppleScript: born-digital PDFs with a full text layer skip OCR (see [Deciding What to OCR](#deciding-what-to-ocr)).
- **Password-protected PDFs skip OCR.** HBR articles, for example, carry an owner password: they open normally and have a full text layer, but their text can't be read from the raw file, so they look like scans. OCR always fails on them. The importer detects the encryption and skips it.
- **OCR produces a new record.** The MCP server's `ocr_record` leaves the original in place, so the importer trashes that original — which it created moments earlier in the same run — once the OCR'd copy is confirmed.
- **No 120-second limit.** The MCP server gives DEVONthink up to 900 seconds per call, so the AppleScript's timeout workarounds don't apply. The OCR timeout argument still bounds how long the importer waits.

### Existing Records Are Never Changed

Two rules protect what is already in your database:

- **The importer only talks to DEVONthink through the MCP server.** It never reads or writes files inside a database package.
- **It never modifies, OCRs or trashes a record it did not create in the same run.** When a file's hash is already in DEVONthink, the existing record is only *replicated* into the destination group — the same record, now in two places. Its name, tags, metadata, annotations and links are untouched.

Before replicating, the importer checks that the match really is the same document: the record's stored `sourcehash` must equal the file's exactly, the record must be a PDF, and the page counts must agree (OCR and highlighting never change a page count; a merged or replaced document does). If no matching record passes, the import **fails** rather than filing the document against the wrong record.

### The sourcehash

`sourcehash` is the SHA-256 of the **source file on disk**, computed before import. Because it is taken outside DEVONthink, it names the file permanently — the OCR'd record carries it even though its bytes differ.

The Research Assistant Platform computes the same value independently and writes it into Obsidian note frontmatter as `sourcehash:`, so the two stay in agreement.

### Pass or Fail

The importer runs under the menu-bar app, which only shows failures:

| Outcome | You see | The file |
|---------|---------|----------|
| Pass | nothing | moved to `_Archived` |
| Fail | notification *"Import Failed: \<file\>: \<reason\>"*; after 3 tries, *"Import Failed Permanently"* | **stays in the import folder** |

So there are no warnings. Anything that could lose content or file a document against the wrong record fails; everything else passes. A failure never changes DEVONthink.

| Situation | Outcome |
|-----------|---------|
| New file, OCR'd | pass (`success`) |
| New file, OCR skipped or failed, has text | pass (`imported`) |
| New file with no text at all | fail (1008) |
| Already in DEVONthink, verified | pass (`replicated`) |
| Hash matches a record that doesn't verify | fail (1012) |

An interrupted run can leave a document un-OCR'd, or leave an extra copy beside its OCR'd version. The importer leaves those alone rather than guessing; the audit reports them.

### Bibliographic Enrichment

After import, records with a detected DOI are enriched from CrossRef; records with an ISBN (and no DOI) from Google Books / Open Library. Journal, authors, abstract, year and similar fields land in custom metadata. Enrichment never renames records unless `--enrich-rename` is set, and a failure there never fails the import.

Set `UNPAYWALL_CONTACT_EMAIL` in `config/.env` to also look up open-access PDF links. This sends the address to Unpaywall, so it is opt-in.

### Output

Each run writes these lines to the importer log (`~/Library/Logs/rap-importer.log`):

| Line | Meaning |
|------|---------|
| `success` | Imported and OCR'd |
| `imported` | Imported without OCR (born-digital, password-protected, or OCR failed) |
| `replicated` | Already in DEVONthink; filed into this group too |
| `record=<uuid>` | The DEVONthink record |
| `name="…" location=/…/` | Its name — DEVONthink often renames records to the article title — and the group it was filed in |
| `sourcehash=<hex>` | The file's hash |

`TIMING:` lines follow on stderr. Error codes 1000–1008 match the AppleScript. New: 1009 MCP server unreachable, 1010 refused to trash a record the run did not create, 1011 could not stamp `sourcehash`, 1012 hash matched but the record did not verify, 1013 replication did not land.

### Auditing Imports

To check what actually landed — the menu bar can't tell you — run the read-only audit:

```bash
uv run python scripts/audit_imports.py --since 2026-09-21   # files archived since a date
uv run python scripts/audit_imports.py --problems-only       # the whole archive
```

It hashes each PDF in `_Archived` and reports it as **found**, **duplicate**, **ambiguous**, **trashed** (only in the DEVONthink trash), **missing** or **skipped**, with the record's name, location and word count. `--since` uses the time a file was moved into the archive, since moving a file keeps its modified date. The audit can only look: it refuses to call any DEVONthink tool that changes something.

### Manual Test

Never drop test files into the live watch folder — the whole pipeline would run on them. Call the script directly:

```bash
uv run python scripts/devonthink_importer.py \
    /path/to/file.pdf \
    "Liberty.University/_MCPTest/file.pdf"
```

## The Importer Script

> This section describes the **AppleScript importer**, kept as a fallback. See [The MCP Importer](#the-mcp-importer) for the default.

### Source Location

```
scripts/
├── devonthink_importer.applescript  # Source (editable)
└── devonthink_importer.scpt         # Compiled (executable)
```

### Compilation

After editing the `.applescript` file, compile it:

```bash
osacompile -o scripts/devonthink_importer.scpt scripts/devonthink_importer.applescript
```

### Script Interface

The script accepts two required arguments and one optional:

```applescript
on run argv
    set filePath to item 1 of argv      -- Full POSIX path
    set relativePath to item 2 of argv  -- Path from watch folder
    -- item 3 of argv                   -- Optional: OCR timeout in seconds
    -- ...
end run
```

**Example invocation:**
```bash
osascript scripts/devonthink_importer.scpt \
    "/Users/you/Inbox/Research/Papers/article.pdf" \
    "Research/Papers/article.pdf" \
    "300"
```

### OCR Timeouts

AppleScript waits a default of **120 seconds** for a reply from another
application. OCR of a long document routinely exceeds this, and when it does
the *wait* aborts with `AppleEvent timed out (-1712)` while DEVONthink carries
on working in the background. The orphaned job then starves the next file's
`ocr file` call, which returns no record — surfacing as
`OCR did not return a record (1006)` on an unrelated document.

The script therefore wraps its DEVONthink calls in explicit `with timeout`
blocks. Configure the OCR wait from `config.json`:

```json
{
  "name": "DEVONthink Import",
  "type": "applescript",
  "path": "scripts/devonthink_importer.scpt",
  "args": ["{file_path}", "{relative_path}", "300"],
  "timeout": 600
}
```

**The two values are not interchangeable, and their order matters:**

| Setting | Layer | Effect |
|---------|-------|--------|
| 3rd arg (`300`) | AppleScript Apple Event | How long to wait for DEVONthink to finish OCR |
| `timeout` (`600`) | Python `subprocess` | Hard ceiling on the whole `osascript` process |

The Python `timeout` **must exceed** the AppleScript value. If it does not,
`osascript` is killed before the AppleScript timeout fires, replacing a clean,
diagnosable error with an opaque process kill — and leaving DEVONthink still
OCRing.

### OCR Fallback

Some born-digital PDFs wedge DEVONthink's OCR engine indefinitely: it sits at
0% CPU, never replies, and does so regardless of destination database or group.
Those same files import instantly via `import` and already expose a complete
text layer, so OCR was never needed.

When OCR times out, the script falls back to a plain `import` so the document
still lands in the correct group with its hash metadata intact, and returns
`"imported"` rather than `"success"`.

### Deciding What to OCR

`needsOCR()` skips OCR only when a PDF's existing text layer is unmistakable,
measured by `scripts/pdf_text_stats.py` (which reports
`<pages> <text_chars> <chars_per_page>`). The threshold lives in the
`skipOCRAboveCharsPerPage` property, default **1000**.

The bias is deliberate: a needless OCR pass costs seconds, but a wrongly
skipped one leaves a document unsearchable. Measured across a research corpus:

| chars/page | Character | Decision |
|------------|-----------|----------|
| 0 | True scans | OCR |
| 13 – 41 | Near-scans | OCR |
| 89 – 91 | Thin/partial text layer | OCR |
| 146 – 1000 | Born-digital, moderate text | OCR |
| > 1000 | Unmistakable text layer | Skip |

A file that cannot be parsed at all (0 pages) is always OCR'd, since its text
layer cannot be proven.

### Searchability Guarantee

After import, the script reads back the record's `word count`. A record with
zero words is filed correctly and looks entirely normal in DEVONthink, but is
invisible to every search — so the script raises error **1008** rather than
letting it pass silently:

```
Imported but NOT searchable (no text layer, OCR unavailable): <path>
```

This is the one failure mode worth surfacing loudly: it only occurs when a
document has no text layer *and* OCR could not supply one, which needs manual
attention.

### Orphan Recovery

Duplicate detection relies on the `sourceHash` custom metadata, which can only
be written *after* the record exists. If a run dies in that window — the Apple
Event times out mid-import, the process is killed, or OCR completes after the
script stopped waiting — the record exists but carries no hash. It is invisible
to the hash search, so the next attempt would OCR the file again and leave a
second copy behind.

Before creating anything, the script looks in the destination group for a record
whose `filename` matches the source file and which has **no** `sourceHash`. That
combination is the signature of an interrupted run. The record is adopted:
stamped with the hash and reused, returning `"recovered"`.

The check runs at two points:

| Point | Recovers from |
|-------|---------------|
| Before attempting OCR | a record left by an earlier failed run |
| Before the import fallback | an OCR that completed after the script gave up |

The second matters because `-1712` means DEVONthink stopped *replying*, not that
it stopped *working*. Importing straight away would create a second copy of a
document the engine was still finishing.

Matching uses `filename` rather than `name`: DEVONthink strips the extension
from `name`, and smart rules are more likely to rewrite `name` than `filename`.
If you add a smart rule that renames files on import, revisit this — a renamed
record can no longer be recognised as an orphan.

### Path Parsing

The script parses `relativePath` to determine routing:

```
Research/Papers/article.pdf
│        │      └── filename
│        └── group_path
└── database
```

```applescript
-- Parse path components
set pathComponents to my splitPath(relativePath)
set databaseName to item 1 of pathComponents
set groupPath to items 2 thru -2 of pathComponents as text
set fileName to last item of pathComponents
```

## OCR Import

### Basic OCR Import

```applescript
tell application id "DNtp"
    set theDB to database databaseName
    set destGroup to create location groupPath in theDB

    -- OCR and import
    set theRecord to ocr file filePath to destGroup
end tell
```

### OCR Options

DEVONthink's OCR uses ABBYY FineReader:

| Setting | Location | Options |
|---------|----------|---------|
| Language | Preferences → OCR | Multiple languages |
| Quality | Preferences → OCR | Fast, Balanced, Accurate |
| PDF Type | Preferences → OCR | Searchable, Text-only |

### Non-OCR Import

For already-searchable PDFs:

```applescript
tell application id "DNtp"
    set theRecord to import filePath to destGroup
end tell
```

### Conditional OCR

Check if OCR is needed:

```applescript
tell application id "DNtp"
    -- Import first
    set theRecord to import filePath to destGroup

    -- Check if searchable
    if word count of theRecord is 0 then
        -- Needs OCR
        set theRecord to ocr record theRecord
    end if
end tell
```

## Smart Rules

### Triggering Smart Rules

> **The `trigger` parameter filters rules.** `perform smart rule ... trigger OCR event` runs only rules whose trigger includes **On OCR**. DEVONthink's stock rules (Download Bibliographic Metadata, Apply Chat suggestions, and others) are **On Demand**, so the AppleScript importer's call has never run any of them. The MCP importer does bibliographic enrichment directly instead — see [Bibliographic Enrichment](#bibliographic-enrichment). The MCP server has no smart-rule tool.

After import, trigger smart rules:

```applescript
tell application id "DNtp"
    set theRecord to ocr file filePath to destGroup

    -- Trigger rules for this record
    perform smart rule record theRecord trigger import event
end tell
```

### Trigger Events

| Event | When Triggered |
|-------|----------------|
| `import event` | After import |
| `OCR event` | After OCR |
| `create event` | After record creation |
| `open event` | When record opened |

### Common Smart Rules

**Auto-tagging by group:**
- Condition: Group is "Research"
- Action: Add tag "research"

**Move by date:**
- Condition: Date is this year
- Action: Move to group "2024"

**Apply labels:**
- Condition: Kind is PDF
- Action: Set label to "Unread"

## Error Handling

### Script Error Handling

```applescript
on run argv
    try
        -- Main logic
        set filePath to item 1 of argv
        set relativePath to item 2 of argv

        tell application id "DNtp"
            -- Import logic
        end tell

        return "success"

    on error errMsg number errNum
        -- Log error
        do shell script "echo 'Error " & errNum & ": " & errMsg & "' >> /tmp/devonthink_import.log"
        error errMsg number errNum
    end try
end run
```

### Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| "Database not found" | Database name mismatch | Check spelling, case-sensitivity |
| "Application isn't running" | DEVONthink not open | Start DEVONthink first |
| "Access not allowed" | Permission denied | Grant Automation permission |
| "File not found" | Invalid path | Check file exists, use POSIX path |

### Validating Database Names

```applescript
on getDatabaseByName(dbName)
    tell application id "DNtp"
        set allDBs to databases
        repeat with db in allDBs
            if name of db is dbName then
                return db
            end if
        end repeat
    end tell
    error "Database not found: " & dbName
end getDatabaseByName
```

## Complete Script Example

```applescript
(*
    DEVONthink Importer Script

    Arguments:
        1. filePath - Full POSIX path to file
        2. relativePath - Path from watch folder (Database/Group/file.pdf)

    Returns: "success" or throws error
*)

on run argv
    -- Validate arguments
    if (count of argv) < 2 then
        error "Usage: osascript devonthink_importer.scpt <file_path> <relative_path>"
    end if

    set filePath to item 1 of argv
    set relativePath to item 2 of argv

    try
        -- Parse relative path
        set pathParts to my splitPath(relativePath)

        if (count of pathParts) < 2 then
            error "Invalid path structure: " & relativePath
        end if

        set databaseName to item 1 of pathParts
        set fileName to last item of pathParts

        -- Build group path (everything between database and filename)
        if (count of pathParts) > 2 then
            set groupPath to my joinPath(items 2 thru -2 of pathParts)
        else
            set groupPath to ""
        end if

        tell application id "DNtp"
            -- Get or validate database
            set theDB to my getDatabaseByName(databaseName)

            -- Create destination group
            if groupPath is not "" then
                set destGroup to create location groupPath in theDB
            else
                set destGroup to incoming group of theDB
            end if

            -- OCR and import
            set theRecord to ocr file filePath to destGroup

            -- Trigger smart rules
            perform smart rule record theRecord trigger import event

        end tell

        return "success"

    on error errMsg number errNum
        error "Import failed: " & errMsg number errNum
    end try
end run

-- Helper: Split path by /
on splitPath(posixPath)
    set oldDelim to AppleScript's text item delimiters
    set AppleScript's text item delimiters to "/"
    set pathParts to text items of posixPath
    set AppleScript's text item delimiters to oldDelim

    -- Remove empty items
    set cleanParts to {}
    repeat with part in pathParts
        if part is not "" then
            set end of cleanParts to part as text
        end if
    end repeat

    return cleanParts
end splitPath

-- Helper: Join path with /
on joinPath(pathParts)
    set oldDelim to AppleScript's text item delimiters
    set AppleScript's text item delimiters to "/"
    set joinedPath to pathParts as text
    set AppleScript's text item delimiters to oldDelim
    return joinedPath
end joinPath

-- Helper: Get database by name
on getDatabaseByName(dbName)
    tell application id "DNtp"
        set allDBs to databases
        repeat with db in allDBs
            if name of db is dbName then
                return db
            end if
        end repeat
    end tell
    error "Database not found: " & dbName
end getDatabaseByName
```

## Scripting Dictionary Reference

View DEVONthink's full scripting dictionary:

```bash
# View in Terminal
sdef /Applications/DEVONthink\ 3.app | less

# Open in Script Editor
open -a "Script Editor" /Applications/DEVONthink\ 3.app
# Then: File → Open Dictionary → DEVONthink 3
```

### Key Commands

| Command | Description |
|---------|-------------|
| `import` | Import file without OCR |
| `ocr file` | Import with OCR |
| `ocr record` | OCR existing record |
| `create location` | Create nested groups |
| `perform smart rule` | Trigger smart rules |
| `move record` | Move to different group |
| `replicate record` | Create replicant |
| `duplicate record` | Create duplicate |

### Key Properties

| Property | Type | Description |
|----------|------|-------------|
| `name` | text | Record/group name |
| `path` | text | File system path |
| `URL` | text | DEVONthink URL |
| `tags` | list | Assigned tags |
| `label` | integer | Color label (0-7) |
| `rating` | integer | Star rating (0-5) |
| `word count` | integer | Searchable words |

## Testing

### Test Database Connection

```bash
osascript -e 'tell application id "DNtp" to get name of databases'
```

### Test Import

```bash
# Create test file
echo "Test content" > /tmp/test.pdf

# Test import
osascript scripts/devonthink_importer.scpt \
    "/tmp/test.pdf" \
    "Inbox/test.pdf"
```

### Debug Logging

Add logging to your script:

```applescript
on logMessage(msg)
    do shell script "echo '" & msg & "' >> ~/Library/Logs/devonthink_import.log"
end logMessage

-- Usage
my logMessage("Importing: " & filePath)
```

---

**Previous:** [[Pipeline-Configuration]] - Script chaining and routing
**Next:** [[Obsidian-Utils-Overview]] - Features and usage

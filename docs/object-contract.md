# `objects` collection - client-side contract

The sync server is blob-agnostic: it stores a generic envelope and enforces only
that an authenticated user reads/writes their own rows. Every app-specific rule
below is enforced by CLIENTS, not the server. A violation will be accepted by
the server and can silently corrupt sync. Any app integrating with this server
MUST follow this contract.

## Envelope fields

| Field | Plaintext? | Meaning |
|-------|-----------|---------|
| `user` | yes | Owner relation (auth). |
| `app_name` | yes | Owning app id (e.g. `maibuk`). Set on every write. |
| `kind` | yes | Object type. maibuk: `book`, `note`, `canvas`, `presentation`, `media`, `version`, `metric`. |
| `key` | yes | Dedup/upsert identity within `(user, app_name, kind)`. |
| `group` | yes | Optional secondary filter. maibuk: set on `version` (= bookId) only. |
| `checksum` | yes | Content hash for change detection without download. `media` is the exception: see below. |
| `deleted` | yes | Soft-delete flag. |
| `meta` | ENCRYPTED | Opaque descriptive metadata (names, counts, timestamps...). |
| `content` | ENCRYPTED | Opaque payload blob (<=50MB), optional. |
| `created`/`updated` | yes (server) | Autodates; `updated` drives `updated > since` pulls. |

## Rules

1. `kind` vocabulary is fixed per app; new types add a documented `kind`, not a server change.
2. Only `app_name`, `kind`, `key`, `group`, `checksum`, `deleted` may be plaintext. All descriptive data goes in encrypted `meta`/`content`.
3. `version` and `metric` objects are immutable -- never rewrite their content; corrections are new objects. A `version` may move once to `deleted = true` (a tombstone, content cleared) and never back.
4. Deletes are soft: set `deleted = true`. Never hard-delete (peers learn of removals via incremental pull). A soft delete frees the payload: the server clears `content` on any create or update with `deleted = true` (`pb_hooks/objects.pb.js`), and clients send it cleared too. The row stays, so a deleted key cannot be created again; a client that brings an item back updates the deleted row.
5. List-and-compare reads filter `deleted = false`; incremental (`updated > since`) reads must NOT filter `deleted`.
6. The encrypted `meta` envelope embeds a `v` (formatVersion); bump it on envelope changes. The server never gates format.

## maibuk kinds

| `kind` | `key` | `group` | Mutable? | `content` |
|--------|-------|---------|----------|-----------|
| `book` | book id | unset | yes | Whole book snapshot (book + chapters). |
| `note` | note id | unset | yes | Whole note snapshot. |
| `canvas` | canvas id | unset | yes | Whole canvas document (nodes, edges, embedded images). |
| `presentation` | presentation id | unset | yes | Whole presentation document (slides, builds, transitions, notes). Media is referenced by `media` key, never embedded. |
| `media` | random UUID | unset | no; tombstone and restore only | One file a presentation uses: a picture, GIF, video, or audio. |
| `version` | version id | book id | no (rule 3); tombstone only | Book version snapshot. |
| `metric` | client row id | unset | no (rule 3) | Writing metric row (in `meta`). |

### `canvas`

- One object per canvas, synced as a whole document: a concurrent edit on two devices is a whole-canvas conflict, never a per-node merge.
- The viewport (pan and zoom) is device-local. It is excluded from `content` and from `checksum`, so moving the view never changes the object.
- The payload carries its own `schemaVersion`. A client that pulls a canvas with a newer `schemaVersion` than it understands stores it read-only and never pushes it back.
- Note references inside a canvas point at `note` keys. Deleting a note never rewrites canvases; the reference is kept and shown as missing.
- Embedded images can make a canvas several MB. The 50MB `content` limit (`pb_migrations/007_objects.js`) applies unchanged; clients do not cap size themselves and surface the server's rejection as a sync error.
- Deleting a canvas follows rule 4 (`deleted = true`).

### `presentation`

- One object per presentation, synced as a whole document: a concurrent edit on two devices is a whole-presentation conflict, never a per-slide merge.
- The pin and the edit date are not part of `checksum`.
- The payload carries its own `schemaVersion`. A client that pulls a presentation with a newer `schemaVersion` than it understands stores it unchanged and read-only, and never pushes it back.
- A client uploads the `media` a presentation references before it pushes the presentation. A reference whose `media` is missing is kept and shown as missing.
- Deleting a presentation follows rule 4 (`deleted = true`).

### `media`

- `key` is a random UUID made on the device that added the file. `checksum` repeats the key. Neither is ever derived from the content: both are plaintext, and a content hash would let the server recognize a known file.
- A file never changes. A different file is a new object, so each file uploads once.
- The decrypted `content` is one byte with the length of the MIME type, the MIME type in UTF-8, then the bytes of the file. The server sees the size and nothing else about it.
- A file that does not fit the 50MB `content` limit once encrypted stays on the device that added it. The other devices show it as missing.
- A client that holds a file the server lacks, or has as `deleted`, uploads it again when a live presentation references it. For a deleted row that is an update (rule 4).
- A client tombstones a `media` object only after a complete two-way sync in which it holds every live presentation exactly as the server does, none of them references the file, and the object is older than 24 hours. The delay protects a file whose presentation another device has yet to push.

### `version`

- One object per Version, pushed once and never rewritten.
- Which Versions to keep is the client's rule (maibuk ADR 0033): every device computes the same kept set from the `version` metadata, downloads only kept Versions, and tombstones the rest (`deleted = true`, content cleared). A tombstone wins over any local copy.
- Renaming a Version creates a new `version` object and tombstones the old one; `meta` is never rewritten.
- Deleting a Book tombstones its `version` objects. The server does not cascade: that is an app rule.

# Telegram Reader Skill

Read your Telegram messages directly from the macOS app's local encrypted database. No bot token, no API, no export — just your own data on your own machine.

Created by the founder of [writingmate.ai](https://writingmate.ai), [aidictation.com](https://aidictation.com), and [mentioned.to](https://mentioned.to).

## What This Skill Can Do

- **Recent messages**: see what came in while you were away
- **Peer/contact list**: browse all your chats with IDs
- **Chat history**: read a specific conversation
- **Search**: find messages by text across all chats
- **Stats**: database size, table counts, most recent message time

All read-only. Never modifies the Telegram database.

## How It Works

The Telegram macOS app (Keepcoder) stores all messages in a SQLCipher-encrypted SQLite database. This skill:

1. Decrypts the key file using AES-256-CBC
2. Opens the database with SQLCipher4
3. Parses Telegram's Postbox binary format to extract readable text
4. Maps peer IDs to contact names

## Quick Start

```bash
# 1. Install dependencies
pip install sqlcipher3 pycryptodomex mmh3==4.1.0

# 2. Check it works
scripts/tg-reader stats

# 3. See your contacts
scripts/tg-reader peers

# 4. Read recent messages
scripts/tg-reader recent --limit 30

# 5. Search
scripts/tg-reader search --query "meeting"

# 6. Read a specific chat
scripts/tg-reader chat --peer-id 12345 --limit 50
```

Or use the built-in venv setup:

```bash
scripts/tg-reader --setup
source .venv/bin/activate
scripts/tg-reader stats
```

## Commands

| Command | Description | Key flags |
|---------|-------------|-----------|
| `stats` | DB stats and decryption check | — |
| `peers` | List contacts/chats | `--limit` |
| `recent` | Recent messages | `--limit`, `--minutes` |
| `chat` | Messages from one chat | `--peer-id` (required), `--limit` |
| `search` | Search all messages | `--query` (required), `--limit` |

## Passcode Lock

If you have Passcode Lock enabled in Telegram settings, set:

```bash
TG_LOCAL_PASSCODE="your-passcode" scripts/tg-reader recent
```

Without Passcode Lock, the default key derivation works automatically.

## Important Notes

- **Read-only** — never modifies the Telegram database
- **Point-in-time snapshot** — the DB reflects data from when Telegram was last open, not real-time
- **macOS only** — reads from the Keepcoder Telegram app's Group Container
- **Personal data** — message content stays on your machine, never transmitted

## Requirements

- macOS with [Telegram](https://macos.telegram.org/) installed
- Python 3.10+
- `sqlcipher3`, `pycryptodomex`, `mmh3==4.1.0`

## Database Location

```
~/Library/Group Containers/6N38VWS5BX.ru.keepcoder.Telegram/stable/
├── .tempkeyEncrypted                    # Encryption key
└── account-{id}/postbox/db/
    └── db_sqlite                        # Encrypted message database
```

## Technical Details

- **Cipher**: SQLCipher 4 with AES-256, HMAC-SHA512, 32-byte plaintext header
- **Key file**: AES-256-CBC encrypted, derived from SHA-512 of passcode
- **Message format**: Postbox binary blobs with length-prefixed UTF-8 strings
- **Message key**: 20 bytes big-endian: peer_id(8) + namespace(4) + timestamp(4) + msg_id(4)

# MongoDB number list (disabled)

## What it was for

`erechnung` keeps every issued invoice number so that none is used twice.
By default this list is a local file, `~/.config/erechnung/numbers.json`.
The original script can additionally keep the list in a MongoDB collection (`application_db.invoice_numbers`, one document per number, unique `_id`), so several machines share one list and a number can be reserved atomically.

## Status in this copy

MongoDB support is **commented out**. The script uses only the local file.

- `mongo_uri()` and the original `mongo_collection()` are commented out in the script; a stub `mongo_collection()` returns `None`.
- The `--sync-numbers` option and its handler are commented out.
- `pymongo` is no longer a dependency.

All other code paths still handle "no collection", so nothing else had to change.

## Re-enabling it

1. In `erechnung`, add `"pymongo"` to the `dependencies` list at the top.
2. Uncomment `mongo_uri()` and `mongo_collection()`, and delete the stub `mongo_collection()` below them.
3. Uncomment the `--sync-numbers` option and its handler in `main()`.
4. Provide the connection string in the `MONGODB_URI` environment variable.
   The original script also falls back to the `env` section of `~/.claude/settings.json`; remove that fallback if you do not want it.
5. Run `erechnung --sync-numbers` once to push the local numbers into the collection.

The database name defaults to `application_db` (`MONGO_DB_DEFAULT`) if the URI names none; the collection is `invoice_numbers` (`MONGO_COLLECTION`).
If MongoDB is unreachable, the script prints a warning and falls back to the local list.

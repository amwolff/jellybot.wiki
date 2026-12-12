jellybot keeps a local database at `~/.cache/jellybot/jellybot.db`. To use a different path, use `--db`.

## Contents

The database has these records:

- File hashes.
- The identity of each file (only the IDs). Because of this, a file keeps its identity if you rename it (see [Names with IDs](Names-with-IDs#identity-after-a-rename)).
- The candidate that you select for an ambiguous file (see [The TUI](The-TUI#ambiguous-files)).
- The raw responses of the providers.

## Time limits

- jellybot keeps "not found" responses for 30 days.
- jellybot keeps TMDB responses for 180 days. This is a rule of the TMDB terms of use.
- When jellybot reads a record that is older than its time limit, it deletes the record.

To identify a file again before its time limit, press `R` on its row (see [The TUI](The-TUI#identify-a-file-again)).

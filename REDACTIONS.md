# Redactions

This is a copy of the original `bootstrap-v15` repository, which is kept private. These values were replaced throughout the git history:

- `[REDACTED-TELEGRAM-TOKEN]`: the token of a Telegram bot that no longer exists
- `[REDACTED-TELEGRAM-ID]`: a Telegram user ID
- `[REDACTED-GATEWAY-KEY]`: a key for a local LLM gateway that no longer runs

Other strings that look like API keys (Sonix, Perplexity, Anthropic) were left in. They first appear in the model's own output, and no source for them was found.

Nothing else in the files or commit messages was changed. Authors and commit dates are the originals. Commit IDs differ from the first affected commit onwards, because git derives them from the content; `REDACTIONS-commit-map.txt` lists each original ID next to its new one.

This note and that list were added afterwards, in the last commit.

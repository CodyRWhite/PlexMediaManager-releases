# Contributing

Spotted a mistake in the release notes, hit a bug in PlexMediaManager (PMM) or have an idea for it?
[Open an issue](https://github.com/CodyRWhite/PlexMediaManager-releases/issues). Please report security problems
[in private](SECURITY.md) instead.

## Feed Files

`releases.json`, `releases.json.sig` and `notes/` are made by the app's release. An edit by hand is **not** accepted:
the feed is signed, and any change to `releases.json` breaks its signature. For a mistake in the notes, open an issue.

## Changes to the Texts

Pull requests for the other texts, such as the README, are welcome.

1. Make a branch for one topic, such as `feature/short-name`.
2. Run the check: `python3 tools/check_repository.py`.
3. Open a pull request into `main`. Say what changes and why.

The checks must pass before it's merged.

**The templates are checked.** Issues and pull requests need text under each heading. Tick each line of the checklist, or write
`(n/a: reason)` after it. A comment says what is still missing, and an edit runs the check again. An incomplete issue
closes after 14 days without an answer.

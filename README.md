# Stevanta releases

This repository holds the public list of Stevanta releases. It has no product code.

- `releases.json` lists the released versions, newest first: version, date, a one-line summary and the notes.
- An install can read it to show "A new version is out" on its System page. It is off by default; turn it on with:

```
AIOPS_RELEASES_URL=https://raw.githubusercontent.com/stevanta-ai/releases/main/releases.json
```

The install asks once a day with one plain request: no cookie, no install identifier, no version.

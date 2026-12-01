# scoop-bialet

Scoop bucket for [Bialet](https://bialet.dev), the web framework that compiles
to one executable: an HTTP server, SQLite, and Wren.

```powershell
scoop bucket add bialet https://github.com/bialet/scoop-bialet
scoop install bialet
```

Then run `bialet` from your app directory.

`bucket/bialet.json` is written by the release workflow in
[bialet/bialet](https://github.com/bialet/bialet) and published with each
version. Do not edit it by hand: the next release overwrites it. The manifest
carries `checkver` and `autoupdate`, so `scoop checkver bialet` and
`scoop update bialet` work as usual.

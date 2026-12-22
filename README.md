# SafeNet Filter updates

SafeNet Filter for Windows 11 looks here for new versions by itself.

- `latest.json` says which version is the newest. It is signed, and the filter
  ignores it if the signature does not match.
- `SafeNetFilter-1.2.0.exe` is the program. The filter only installs it if it
  is exactly the file named in the signed notice.

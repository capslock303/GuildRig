# GuildRig 1.1.2 — Windows collector and Discord bot

## Member workflow (Windows 10/11, x64)

1. In the designated Discord channel, type `/guildrig-setup`. Download the official `GuildRig.exe` from the linked GitHub release.
2. Verify the published SHA-256 checksum. The executable is unsigned; follow your device's security policy. Do not disable antivirus, SmartScreen, or other controls to run it.
3. Double-click the executable. Choose Yes to scan your PC and save `GuildRig.txt` on the Desktop. Open the saved report to review the five fields before submission. If an old report already exists, rename or remove it first. Choosing No does not save a report. The scan can take up to 60 seconds.
4. Type `/guildrig` in the designated channel and attach `GuildRig.txt` to the `report` parameter. Submission authorizes publication of the five fields and your Discord display name to that channel.

The executable uses built-in Windows PowerShell locally; no Python, Go, or separately installed software is required for members. No administrator rights are intended to be necessary. There is no automatic upload, telemetry, or remote execution feature. Windows hardware access may be restricted by device policy. The collector does not bypass those restrictions. Display resolution refers to the Windows primary display bounds, which can reflect display scaling. Unavailable values are reported as N/A or an unknown RAM type. The original `GuildRig.ps1` is also included as an optional inspectable fallback; it writes directly to the Desktop and may overwrite an existing report.

## Upgrade the existing test bot

1. Test `GuildRig.exe` locally before distributing it. Rename the existing Desktop `GuildRig.txt` first. Confirm that declining the scan leaves no report; confirm the five fields in the saved file on accepting and verify upload using the existing `/guildrig` command. Check that the executable refuses to overwrite an existing file.
2. Update the existing public legal documents using `PRIVACY.md` and `TERMS.md` from this package. Compare against the current repository first; the supplied copies use the local v1.0 originals and the operator/contact supplied by the operator. Verify the current documents before publication.
3. At https://github.com/capslock303/GuildRig/releases/new create a release with tag `v1.1.2` and upload `GuildRig.exe` and `SHA256SUMS.txt`. The bot's download URL is pinned to this tag and exact asset filename. Do not change either unless you also change `DOWNLOAD_URL` in `bot.py`. Optionally publish the collector source ZIP as a release asset for transparency. The bot source need not be public.
4. Stop the current bot using Ctrl+C in its existing PowerShell window. Back up the old `bot.py`; replace it with the supplied updated `bot.py` in the original working directory. The parser and requirements are unchanged.
5. In that same PowerShell window run `py bot.py`. The temporary environment variables should remain set unless the window was closed. If not, set the following variables again; never post the token or store it in the repo:

   ```powershell
   $env:GUILDRIG_GUILD_ID = '1577923318588252281'; $env:GUILDRIG_CHANNEL_ID = '1577923422476836985'; $secureToken = Read-Host "Enter GuildRig Bot Token" -AsSecureString; $env:GUILDRIG_DISCORD_TOKEN = [System.Net.NetworkCredential]::new('', $secureToken).Password; Remove-Variable secureToken
   py bot.py
   ```

6. Confirm `/guildrig-setup` appears and returns a private reply with a working release link. Confirm `/guildrig` still posts a valid report, rejects a malformed report, and that both commands reject use outside the designated channel. Keep the bot running while testing.

## Build the collector from source

The Go source under `collector/` embeds the readable `collect.ps1` script. Build using Go on Windows (or cross-compile):

```powershell
cd collector
$env:GOOS='windows'; $env:GOARCH='amd64'; $env:CGO_ENABLED='0'; go build -trimpath -ldflags='-H=windowsgui -s -w' -o ..\GuildRig.exe .
```

Run `go test ./...` with the host's native GOOS/GOARCH (clear cross-compile variables first if necessary). For the Python parser run `py -m unittest discover -s tests -v` from the package root. The bot requires Python and `discord.py` on the administrator's host only. The existing bot installation scopes and permissions remain unchanged.

## Validation status

The v1.1.2 collector changes the dialogs only, preserving the hardware collection and report format. The bot retains the v1.1.1 link buttons and uses the new release URL. See the accompanying validation results. The executable is unsigned. Windows runtime and live Discord tests of this release remain necessary.

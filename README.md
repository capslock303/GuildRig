# GuildRig

<p align="center">
  <img src="GuildRig-Demo.gif" width="960" alt="GuildRig Demonstration">
</p>

Question about your computer? Got guildies who can help?

GuildRig is a quick and easy hardware-sharing utility for Discord communities. It is independently hosted and requires no server setup or credentials from Discord administrators.

## For server administrators
ADMINS: 
Click to install GuildRig to your server:  [Install GuildRig](https://discord.com/oauth2/authorize?client_id=1577916298262741033&permissions=19456&scope=bot%20applications.commands&integration_type=0)

Control command access by role and channel in Server Settings > Integrations > GuildRig. The bot requests View Channel, Send Messages and Embed Links; Administrator is not required. Members need permission to view and send messages, and to attach files when submitting reports. Commands work in regular server text channels, not DMs or threads.

## For members (Windows 10/11 x64) - See demo above

1. Enter `/guildrig-setup` to start
2. It will display a button to download a mini-utility — GuildRig.exe (v1.1.2) — and verify its published SHA-256 checksum. The executable is unsigned, so you'll see a Smart Screen warning; click "Run anyway." 
3. A tiny file (GuildRig.txt) will be saved to your desktop.
4. Enter `/guildrig` and attach the new GuildRig.txt file. 
5. Discord chat will see your Motherboard, CPU, RAM, GPU, and your resolution.

No automatic uploads, telemetry or remote execution. The Discord backend is hosted on Cloudflare Workers. GuildRig does not save anything.

[Collector release and source](https://github.com/capslock303/GuildRig/releases/tag/v1.1.2) | [Privacy Policy](PRIVACY.md) | [Terms of Service](TERMS.md)

Support and privacy inquiries: capslocking303@gmail.com.

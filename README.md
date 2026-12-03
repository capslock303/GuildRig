# GuildRig

<p align="center">
  <img src="GuildRig-Demo.gif" width="960" alt="GuildRig Demonstration">
</p>

GuildRig is a voluntary PC hardware-sharing utility for Discord communities. It is independently hosted and requires no server setup or credentials from Discord administrators.

## For server administrators

[Install GuildRig](https://discord.com/oauth2/authorize?client_id=1577916298262741033&permissions=19456&scope=bot%20applications.commands&integration_type=0) once self-service installation is enabled. You need Discord's permission to manage the server. Control command access by role and channel in Server Settings > Integrations > GuildRig. The bot requests View Channel, Send Messages and Embed Links; Administrator is not required. Members need permission to view and send messages, and to attach files when submitting reports. Commands work in regular server text channels, not DMs or threads.

## For members (Windows 10/11 x64)

1. Enter `/guildrig-setup` in an authorized server text channel.
2. Download the official GuildRig.exe (v1.1.2) and verify its published SHA-256 checksum. The executable is unsigned; follow your device security policy and do not disable security controls.
3. Run it and approve the local scan. GuildRig.txt is saved to your Desktop; open and review it before sharing. Rename or remove an existing report before generating another.
4. Enter `/guildrig` and attach GuildRig.txt. Submission publishes the five hardware fields and your Discord display name in the invoking channel.

No automatic uploads, telemetry or remote execution are included in the collector. Reports are validated for structure, not hardware authenticity. The Discord backend is hosted on Cloudflare Workers. GuildRig does not maintain a hardware-profile database.

[Collector release and source](https://github.com/capslock303/GuildRig/releases/tag/v1.1.2) | [Privacy Policy](PRIVACY.md) | [Terms of Service](TERMS.md)

Support and privacy inquiries: capslocking303@gmail.com.

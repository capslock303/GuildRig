# GuildRig — Privacy Policy

**Version:** 1.3  
**Last updated:** December 3, 2026  
**Effective:** Upon publication

GuildRig is an independent, voluntary PC hardware-sharing utility for Discord communities. This Privacy Policy explains how GuildRig handles information. It applies to the official GuildRig Windows report generator (version 1.1.2) and Discord backend (version 1.3).

**Operator:** capslock303  
**Privacy and support contact:** capslocking303@gmail.com

## 1. Information GuildRig processes

### Local hardware report

When you choose to scan your PC using `GuildRig.exe`, the application invokes the built-in Windows PowerShell hardware collector locally. It creates `GuildRig.txt` on your Desktop after you approve the local scan and file creation in a single prompt. The application confirms successful saving; you can open the file to review it before submitting it to Discord. The original `GuildRig.ps1` script remains an optional alternative that creates the same report when run. The report contains five hardware fields:

- Motherboard manufacturer and model;
- Processor model;
- Installed RAM capacity and memory type, when available;
- Graphics adapter model or models; and
- Reported display resolution.

Neither local collector includes network functions or automatically transmits the report. The Discord `/guildrig-setup` command provides a download link hosted on GitHub, which independently processes download requests under its own privacy policy. It does not intentionally include account credentials, usernames, IP addresses, hardware serial numbers, or personal file contents in the generated report. Hardware specifications may nevertheless help distinguish a computer or become associated with an identifiable person when shared with a Discord profile.

### Discord interaction data

If you submit a report through `/guildrig`, Discord receives the attachment and provides GuildRig with the interaction data needed to process the command. GuildRig checks the attachment's filename and size, reads eligible attachments into memory, validates their contents, and processes your Discord display name and server and channel identifiers to publish the summary in the appropriate channel. The cloud backend receives signed Discord interaction requests containing the metadata needed to process commands and uses Discord's API to post the summary and return a private response. Cloudflare Workers hosts the backend and processes interaction requests, report contents in memory and ordinary network and operational metadata as a service provider. The local backup backend may also temporarily cache operational metadata. GuildRig does not use this data to monitor conversations or build user profiles. Server administrators choose whether to install GuildRig and may restrict commands by channel, role or member through Discord. The service accepts reports only from ordinary server text channels where the relevant permissions allow submission and publication; no individual server registration with the operator is required.

## 2. Purpose and voluntary participation

GuildRig processes information to generate, validate and publish hardware summaries, operate the bot, respond to support and privacy requests, and protect the service against misuse. Running the local generator does not authorize publication. Submitting the attachment through `/guildrig` expressly directs GuildRig to publish the validated hardware summary and your display name in the channel where you submit it.

You may inspect, edit or delete your local report before submission. Participation is optional. You may decline to run the generator, decline to upload a report, or stop using GuildRig at any time. Do not submit confidential or personal information in a hardware field or upload a full system diagnostic report.

Cloudflare processes service data under its applicable [privacy policy](https://www.cloudflare.com/privacypolicy/). Where applicable privacy law requires a legal basis, GuildRig processes voluntary submissions to provide the requested service and relies on consent where required. Necessary security, support and legal-compliance processing may rely on another lawful basis as applicable.

## 3. Publication and disclosure

A successful submission creates a separate Discord message containing the five validated hardware fields and your display name. Anyone with access to that channel may view the message and may copy or redistribute it. An error or confirmation response is sent privately to the submitting user.

GuildRig sends the published summary to Discord as necessary to perform your request. The original attachment is not reposted by the bot. Discord may independently process or retain the uploaded attachment, the resulting message and other service data under its own [Privacy Policy](https://discord.com/privacy).

The operator and authorized hosting or support providers, if used, may process information only as necessary to operate and protect GuildRig or respond to requests, subject to applicable safeguards. GuildRig may disclose information where legally required. GuildRig does not sell personal information, share it for targeted advertising, disclose it to data brokers, or use Discord data for AI training or user profiling.

## 4. Storage and retention

The version 1.3 cloud backend processes report contents in memory. Its application code does not save original attachments, maintain a hardware-profile database, or create a persistent report archive, and does not intentionally log report contents or interaction tokens. Cloudflare may independently retain operational and security metadata under its applicable service terms and privacy policy. The local backup backend may temporarily cache operational metadata. GuildRig retains information under its control only for as long as needed to provide the service, resolve legitimate support or security matters, or comply with law.

The local `GuildRig.txt` file remains on your computer until overwritten or deleted; if your Desktop is synchronized with a cloud-storage service, that service may separately handle the file. GuildRig cannot delete that local copy remotely.

Published Discord messages remain subject to Discord's storage and deletion mechanisms and the permissions and moderation practices of the applicable server. The application does not automatically expire published summaries. Discord, channel members and third parties may retain copies beyond GuildRig's control.

## 5. Access, correction and deletion

You may request access to information GuildRig holds about you, correction or deletion of that information, withdrawal of consent where applicable, and exercise of other rights available under applicable privacy law. Use the support contact listed above. For a published report, provide the server and channel, the message link if available, and enough information to confirm that the report is yours. Do not send passwords or account tokens.

The operator will promptly correct or remove information under GuildRig's control when requested, including arranging deletion of the bot's published message, subject to legal retention requirements. If a Discord-side copy or attachment cannot be removed through GuildRig, the operator will explain the limitation and direct you to the appropriate server administrator or Discord privacy controls. Deletion cannot guarantee removal of screenshots, copies or independently retained third-party data.

## 6. Security

GuildRig uses a limited report format, attachment-size checks, input validation and suppression of automated mentions. The operator will apply reasonable administrative and technical safeguards, restrict access to bot credentials and user data, protect retained API data with encryption at rest where applicable, and promptly address suspected unauthorized access, including required notifications to Discord and affected users. No system can guarantee absolute security.

## 7. Age eligibility and location

GuildRig is not directed to children below Discord's applicable minimum age and must not be used by anyone under 13 or the higher minimum age required in their jurisdiction. If the operator learns that GuildRig has obtained data from an ineligible child, it will promptly take appropriate steps to remove the data under its control.

Information may be processed where the bot is hosted and where Discord operates. The operator will apply legally required safeguards for international transfers where applicable.

## 8. Changes and contact

Material changes to this policy will be communicated through the GuildRig application or its designated support location before they take effect, where required. The current policy will remain publicly accessible through the application profile. The operator will obtain any additional permission required before materially expanding data processing.

For privacy inquiries, corrections, deletion requests or security concerns, use the support contact at the beginning of this policy. You may also have the right to complain to a competent data protection authority.

GuildRig is independently operated and is not affiliated with, endorsed by, or operated by Discord or any game publisher.

# Daniel’s Frontier — Website Legal and Technology Notice

17 December 2026 · Free release

Technical update · 27 December 2026 · 0.9.6.2

## Operator and contact

Operator: Aleksander Kapitanidis, an individual based in Sofia 1000, Central district, Bulgaria.

Support and legal enquiries: support@contact.bratochki.com. Privacy requests: privacy@contact.bratochki.com. The game and official community are operated separately from independent distribution and platform providers. These contact addresses do not require a game or Discord account.

## Free release

The current game is completely free to download and play. The official itch.io listing has payments and donations disabled.

## Documents and scope

Read the [Terms of Service](EULA.md), [Privacy Notice](PRIVACY_NOTICE.md) and [Game and Community Rules](GAME_AND_COMMUNITY_RULES.md). Publishing a web revision does not silently replace an agreement already accepted in the game. Where a material contractual change requires agreement, it is presented through the service. You can save or print these pages for your records.

## Website technology and storage

These legal pages are static documents. They contain no advertising analytics, tracking scripts, external fonts or embedded social feeds. Cloudflare may host and protect the pages and process ordinary request metadata and necessary security storage as described in the Privacy Notice. Linked external services have their own terms and data practices. Future non-essential tracking requires a separate assessment and any required consent before activation.

## Software, creative work and AI

Daniel’s Frontier uses Godot .NET, C# and related managed runtime components. Blender is used for editable artwork. The installed package’s LICENSE.txt, THIRD_PARTY_NOTICES.txt and accompanying licence directory identify bundled dependencies and their applicable terms. Public client, updater and server components can differ; this notice does not mean server or development tools are included in the downloadable game.

Generative AI assists development, testing, research, writing, visual concepts and artwork under human direction and review. The game does not provide a generative AI chatbot. The Privacy Notice explains the restriction on sending identifiable game or support records to external AI tools and distinguishes optional user-requested community translation.

Original code and artwork remain protected by their respective rights holders. Open-source engine licences do not make the entire game open source. Nothing here restricts rights granted by applicable third-party licences or mandatory law. Discord, itch.io, Cloudflare and other provider names identify independent services; their inclusion does not imply endorsement.

## Safety and reports

For a security concern, contact support with a concise description, version and reproduction steps. Do not include passwords, tokens or unnecessary player data, publicly disclose exploitable details, test against another person’s account or disrupt live services. A report does not authorize penetration testing. Privacy requests can be made directly at the privacy address without joining Discord.

## Software and services

Daniel's Frontier is developed primarily in C# with Godot's scene, resource,
rendering and UI systems. The Windows release uses these runtime components:

| Component | Role |
| --- | --- |
| DiscordRichPresence and Newtonsoft.Json | Optional Discord desktop activity and message serialization |
| Godot .NET 4.7.2 and GodotSharp | Game engine and managed engine interface |
| .NET 11.0.1 | Windows game runtime |
| Microsoft.Web.WebView2 SDK 1.0.4314.35 | Embedded registration verification; the Evergreen browser runtime is installed/updated separately |
| ASP.NET Core / .NET 11.0.1 | Dedicated server |
| Microsoft.Data.Sqlite.Core 10.0.10, SQLitePCLRaw 3.0.5 and SQLite 3.53.4 | Server persistence |

The dedicated server and owner administration tools are separate from the
public client. Their presence in this notice does not mean they are bundled
with the game or available to other players.

Cloudflare provides network protection and, where enabled, Turnstile verification. Resend handles account recovery email where configured. itch.io distributes the Windows client when listed there. GitHub hosts official client releases
and update metadata. Microsoft supplies WebView2. Contact mail uses the
providers described in the [Privacy Notice](PRIVACY_NOTICE.md).

## Cosmetic previews

In Frontier Atelier you can preview cosmetics on your ship. The public store is read-only. You cannot place orders or make payments. Cosmetic choices never change combat, rewards or progression.

Other pilots can see equipped ship, drone, nameplate and weapon appearances when online appearance sharing is available. Enemy, station, buoy and portal choices stay on the local device.

## Licence texts

See LICENSE.txt, THIRD_PARTY_NOTICES.txt and the accompanying
Licenses/Dependencies directory for the applicable texts and attributions.
See the bundled licence files for version-specific terms. Third-party
licences do not grant reuse rights in unrelated proprietary game code or art.

Official distribution: [Daniel's Frontier releases](https://github.com/arusev-fce/DanielsFrontier-Releases/releases).

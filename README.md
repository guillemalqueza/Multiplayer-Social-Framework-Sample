# Multiplayer Social Framework – Sample Project

An Unreal Engine 5 sample project that shows how to use **[Multiplayer Social Framework (MSF)](https://github.com/guillemalqueza/Multiplayer-Social-Framework)**, a plugin that unifies **Epic Online Services (EOS)** and the **Discord Social SDK** behind a single API.

The whole UI is built in Blueprints on top of `MSFGameInstanceSubsystem`, so you can open the widgets and see how each feature is used.

📖 **Documentation:** https://guillemalqueza.github.io/Multiplayer-Social-Framework/

🔌 **Plugin repository:** https://github.com/guillemalqueza/Multiplayer-Social-Framework

> This project started as part of the Bachelor's Thesis *Multiplayer Social Framework: Integrating Epic Online Services and Discord Social SDK in Unreal Engine 5* (Video Game Design and Development, CITM – UPC, 2025–2026). The version submitted is preserved as release [`v0.1.0`](https://github.com/guillemalqueza/Multiplayer-Social-Framework-Sample/releases/tag/v0.1.0).

## What's in the demo

The `Demo` map opens a social menu (`WBP_SocialManager`) with one panel for each feature. Use the previous and next buttons to switch between panels.

| Panel | What you can try |
|---|---|
| **Authentication** (`WBP_Panel_Auth`) | Log in to EOS and Discord, including Discord provisional accounts and EOS external auth. |
| **Sessions** (`WBP_Panel_Sessions`) | Create lobbies with a chosen capacity, search for them, join and leave. See who is in the lobby and who is the host. Accept or decline pending invitations, or join from the Epic overlay. |
| **Friends & Chat** (`WBP_Panel_Friends`) | Epic and Discord friend lists with live status, and avatars on Discord. Invite friends to your lobby. Lobby chat and direct messages are available with Discord. |
| **Voice** (`WBP_Panel_Voice`) | Select input and output devices, adjust volume, configure echo cancellation, automatic gain control and noise suppression, mute and deafen, and set each participant's volume and mute. |

All widgets are in `Content/Blueprints`.

## Requirements

- **Unreal Engine 5.7**
- A C++ development environment set up for Unreal Engine
- The **Discord Social SDK Unreal plugin** (`DiscordPartnerSDK`), tested with 1.11.25943. It is not included in this repository (see below).
- An **Epic Developer Portal** product and a **Discord application** of your own
- For Android: Android Studio with the SDK, NDK and JDK versions required by your Unreal Engine version

Tested on **Windows** and **Android**.

## Getting started

### 1. Clone the repository

The plugin is included as a git submodule in `Plugins/MSF`, so clone with `--recursive`:

```
git clone --recursive https://github.com/guillemalqueza/Multiplayer-Social-Framework-Sample.git
```

If you already cloned without `--recursive`:

```
git submodule update --init --recursive
```

> ⚠️ The "Download ZIP" button and the "Source code" archives in releases do not include the submodule. If you use them, download the plugin separately into `Plugins/MSF`.

### 2. Add the Discord Social SDK plugin

Download the **Unreal Engine plugin** of the Discord Social SDK from the [Discord Developer Portal](https://discord.com/developers/docs/discord-social-sdk/overview) and place it in `Plugins/DiscordPartnerSDK`. You should end up with:

```
Plugins/
├── DiscordPartnerSDK/
│   └── DiscordPartnerSDK.uplugin
└── MSF/
    └── MSF.uplugin
```

### 3. Configure your EOS and Discord credentials

The repository does not include any credentials. You need your own:

- **EOS:** create a product in the [Epic Developer Portal](https://dev.epicgames.com/portal). In **Project Settings → Plugins → Epic Online Services**, add an artifact with your client and product IDs. Then set EOS as the default online subsystem and the EOS net driver in `Config/DefaultEngine.ini`.
- **Discord:** create an application in the [Discord Developer Portal](https://discord.com/developers/applications) and set its **Application ID** in **Project Settings → Plugins → Discord Partner SDK**.

Step-by-step instructions and the required `DefaultEngine.ini` sections are in the [plugin README](https://github.com/guillemalqueza/Multiplayer-Social-Framework#configuration).

> The **Login Discord + EOS (Provisional)** button only works with `bUseEAS=False`. The other EOS buttons use an Epic account and need `bUseEAS=True`. See [Epic account or external token](https://github.com/guillemalqueza/Multiplayer-Social-Framework#epic-account-or-external-token).

### 4. Build and run

1. Generate the project files for your IDE and build the `MSFSampleEditor` target, or open `MSFSample.uproject` and let Unreal compile the modules.
2. Open the `Demo` map and press **Play**.

## Testing with several users

Multiplayer features need at least two players. To test on a single computer:

- **Run several instances:** in the Play options, set **Number of Players** to 2 or more and use **Play Standalone** (Net Mode: Standalone).
- **EOS:** use the [EOS Dev Auth Tool](https://dev.epicgames.com/docs/epic-account-services/developer-authentication-tool). Create one credential per test account (for example `user1` and `user2`) and log in with `ExternalAuthType = developer`, `ExternalAuthId = localhost:<port>` and `ExternalAuthToken = <credential name>`. The authentication panel Blueprint can be edited to use these values.
- **Discord:** the Discord client only supports one signed-in user at a time. Log in the first instance through the web browser (with the Discord app closed). Then open the Discord app and log in the second instance through it.

## Versions

| Sample | Multiplayer Social Framework | Unreal Engine |
|---|---|---|
| [v0.3.0](https://github.com/guillemalqueza/Multiplayer-Social-Framework-Sample/releases/tag/v0.3.0) | [v0.3.0](https://github.com/guillemalqueza/Multiplayer-Social-Framework/releases/tag/v0.3.0) | 5.7 |
| [v0.2.0](https://github.com/guillemalqueza/Multiplayer-Social-Framework-Sample/releases/tag/v0.2.0) | [v0.2.0](https://github.com/guillemalqueza/Multiplayer-Social-Framework/releases/tag/v0.2.0) | 5.7 |
| [v0.1.0](https://github.com/guillemalqueza/Multiplayer-Social-Framework-Sample/releases/tag/v0.1.0) | [v0.1.0](https://github.com/guillemalqueza/Multiplayer-Social-Framework/releases/tag/v0.1.0) | 5.7 |

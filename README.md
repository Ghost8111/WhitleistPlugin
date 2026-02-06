# DiscordWhitelist

A Discord-integrated whitelist verification system for Minecraft servers.

## Features

- Players submit their Minecraft username in a Discord channel
- Staff members approve/deny requests using emoji reactions (✅/❌)
- Automatic whitelist management
- Role-based permissions (only staff can approve)
- Username validation
- Duplicate detection
- Fully customizable messages

## Setup

### 1. Create Discord Bot

1. Go to https://discord.com/developers/applications
2. Create a new application
3. Go to the "Bot" section and create a bot
4. Enable these Privileged Gateway Intents:
   - Message Content Intent
   - Server Members Intent
5. Copy the bot token

### 2. Invite Bot to Server

Use this URL (replace CLIENT_ID with your application's client ID):
```
https://discord.com/oauth2/authorize?client_id=CLIENT_ID&permissions=274877975616&scope=bot
```

Required permissions:
- Read Messages/View Channels
- Send Messages
- Manage Messages
- Add Reactions
- Read Message History

### 3. Get Discord IDs

1. Enable Developer Mode in Discord (Settings > Advanced > Developer Mode)
2. Right-click the channel where players will submit requests → Copy ID
3. Right-click your staff role → Copy ID

### 4. Configure Plugin

Edit `config.yml`:
- Set `bot-token` to your Discord bot token
- Set `channel-id` to the whitelist request channel ID
- Set `staff-role-id` to your staff role ID

### 5. Start Plugin

Place the plugin JAR in your server's `plugins` folder and restart the server.

## Usage

### For Players
Simply type your Minecraft username in the designated Discord channel.

### For Staff
React with ✅ to approve or ❌ to deny whitelist requests.

### Commands
- `/discordwhitelist reload` - Reload configuration

## Configuration

All messages, validation settings, and behavior can be customized in `config.yml`.

## Requirements

- Java 17 or higher
- Spigot/Paper 1.8+ (tested on 1.21.4)
- Discord Bot with proper intents enabled
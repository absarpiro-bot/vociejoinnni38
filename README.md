# Discord VC Keeper

This bot joins one configured Discord voice channel, self-muted and self-deafened.

## Required environment variables

- `DISCORD_TOKEN`: Discord bot token
- `GUILD_ID`: Discord server ID
- `CHANNEL_ID`: Target voice channel ID

## Run locally

1. Install Node.js 20 or newer.
2. Run `npm install`.
3. Copy `.env.example` to `.env`.
4. Put your real values in `.env`.
5. Run `npm start`.

## Deploying

For a cloud host, upload the project files to GitHub, then add the three environment
variables in the host's private Variables / Environment settings. Do not commit `.env`.

Start command: `npm start` (or `node index.js`).

The bot needs permission to View Channel and Connect in the target voice channel.
The bot must already be invited to the server.

Hosting availability and 24/7 uptime depend on the hosting provider and its plan.

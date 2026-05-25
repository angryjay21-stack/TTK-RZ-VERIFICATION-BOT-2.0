# TTK Verification Bot

A simple Discord.js v14 verification bot. It sends a verification embed with your TTK RZ image and a button. When a member clicks the button, the bot gives them your chosen verified role.

## Railway Variables

Add these in Railway > your project > Variables:

```env
DISCORD_TOKEN=your_bot_token
VERIFY_CHANNEL_ID=your_verify_channel_id
VERIFY_ROLE_ID=your_verified_role_id
PANEL_TITLE=TTK 𝐕𝐄𝐑𝐈𝐅𝐈𝐂𝐀𝐓𝐈𝐎𝐍✅ BOT
PANEL_DESCRIPTION=Please Verify To Get Access To TTK RZ
BUTTON_LABEL=Verify
BUTTON_EMOJI=✅
```

## Start command

Railway should use:

```bash
npm start
```

## Discord invite permissions

The bot needs:
- Manage Roles
- Send Messages
- Embed Links
- Attach Files
- Use External Emojis is optional

Use this permissions number in your OAuth2 URL:

```text
268454912
```

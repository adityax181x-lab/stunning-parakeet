# ARJUN VOTE — Railway deployment

This repository is arranged for a Railway **worker** deployment. It uses long polling and does not need a public web domain.

## 1. Create the GitHub repository

1. Extract this ZIP.
2. Upload **all files inside the extracted folder** to the root of a new GitHub repository.
3. Confirm `main.py`, `requirements.txt`, and `railway.json` are visible at the repository root (not nested inside another folder).

## 2. Deploy on Railway

1. Create a new Railway project and deploy from the new GitHub repository.
2. Railway reads `railway.json`; the start command is `python -u main.py`.
3. Wait for the build to finish, then open the service's **Deploy Logs**.
4. In **Variables**, add the values below and redeploy if required.

## 3. Required / optional variables

| Variable | Required | Value |
|---|---|---|
| `BOT_TOKEN` | Yes | Token from BotFather. Keep it private. |
| `OWNER_ID` | Yes for correct admin access | Your numeric Telegram user ID. |
| `LOG_CHANNEL_ID` | Recommended | Numeric log channel ID, usually starts with `-100`. Add the bot as channel admin with permission to post. |
| `BOT_USERNAME` | Optional | Bot username without `@`; used for the Connect button. |
| `SUPER_ADMIN_IDS` | Optional | Comma-separated numeric Telegram user IDs. |
| `DATA_FILE` | Optional | Defaults to `bot_data.json`. For persistence, set to `/app/data/bot_data.json` after mounting a Railway Volume at `/app/data`. |
| `LOG_LEVEL` | Optional | Defaults to `INFO`. |

Do not paste your bot token into GitHub, chat messages, or screenshots.

## 4. Verify it is running

In Railway Deploy Logs, a successful start should include lines similar to:

- `Booting ARJUN VOTE on Railway`
- `Telegram connection successful: @your_bot_username`
- `Polling is starting...`
- `ARJUN VOTE BOT IS ACTIVE!`

Then open the bot in Telegram and send `/start`.

If the log says `Conflict: terminated by other getUpdates request`, stop/delete the old Railway deployment or any other process using the same bot token. Only one long-polling process should use this token at a time.

If you see `BOT_TOKEN is missing`, add the variable with the exact name `BOT_TOKEN`. If Telegram reports an invalid token, replace it in Railway Variables with the correct BotFather token (never share it).

## 5. Data persistence

Railway's normal container filesystem may be reset during redeploys. To keep giveaway/user data, add a Railway Volume mounted at `/app/data`, then set `DATA_FILE=/app/data/bot_data.json`.

## Validation note

The Python source is syntax-checked before packaging. A live Telegram connection cannot be tested until you add your private `BOT_TOKEN` in Railway.

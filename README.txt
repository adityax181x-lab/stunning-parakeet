ARJUN VOTE — UPDATED DEPLOYMENT FILES

FILES
- main.py: updated bot source
- emojis.json: the 987 custom emoji IDs supplied for this update
- requirements.txt: python-telegram-bot 22.8

RAILWAY DEPLOYMENT
1. Replace your repository's main.py with this updated main.py.
2. Put emojis.json in the SAME root folder as main.py.
3. Keep your existing Railway variables: BOT_TOKEN, OWNER_ID, BOT_USERNAME,
   LOG_CHANNEL_ID, and SUPER_ADMIN_IDS.
4. Redeploy the service.

CUSTOM EMOJI LIMITATION FOR CHANNELS
Telegram's Bot API allows a bot owner with Premium to use custom emoji in
messages sent directly to private chats, groups and supergroups. Channel posts
need the bot's separate Fragment eligibility.

- If the bot does not have that eligibility, leave FRAGMENT_CUSTOM_EMOJI unset
  or set it to false. Custom emojis are used in private/group replies and
  buttons; channel posts use the standard visible emoji fallback so they do
  not fail when Telegram rejects custom emoji entities.
- Set FRAGMENT_CUSTOM_EMOJI=true ONLY if this bot is eligible to use custom
  emoji in channel posts. Then custom emoji IDs and participant-post button
  icons are enabled there too.

CHANGES
- Loads the 987 supplied emoji IDs from emojis.json.
- Converts ordinary visible emojis in bot replies, edited messages, broadcasts,
  and media captions into custom emoji entities wherever Telegram permits.
- Uses IDs from the supplied catalogue for inline button icons.
- Broadcast prompt is plain text:
  📢 BROADCAST → ALL USERS
  Send your message now.
  Send /cancel to abort.
  No HTML-tag help list is shown.
- All creators, including the bot owner and super admins, must currently be
  channel administrators/owners to create a giveaway in that channel.
- Permissions are checked again immediately before the giveaway is saved.
  The bot must also still be an administrator.

TESTING NOTE
The source passes Python syntax compilation. A full Telegram API runtime test
requires installing requirements.txt and running it with your Railway variables.

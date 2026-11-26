# Intermezzo bot upgrade

## Added
- Player nickname/login change (the Minecraft nickname is the authentication login), with uniqueness validation and a persistent 7-day cooldown.
- Player password-change cooldown of 7 days; first password creation starts the cooldown.
- Admin commands: `/admin`, `/block <player> <duration> [reason]`, `/unblock <player>`, `/blocked`, `/rename <player> <nick>`, `/setpass <player> <password>`, `/reply <ticket_id> <text>`, `/close_ticket <ticket_id>`, `/restart`.
- Time durations support hours (`h`), days (`d`) and calendar months (`mo`).
- Support ticket persistence and multi-message admin replies.
- Expired timed blocks are cleared when the server API checks account status.
- Profile no longer displays the password; new password values are no longer written to Google Sheets.

## Important integration notes
- This is a bot-side update. The supplied `intermezzoauth-1.3.3.jar` is a compiled plugin; no plugin source was included. The existing API already authenticates by Minecraft nickname, so renaming the `minecraft_nick` database field makes the new nickname the login. Test this with the exact deployed plugin before production.
- The bot currently stores the authentication password as plaintext in SQLite because the supplied compiled plugin/API contract expects a plaintext comparison. New passwords are not written to Google Sheets or logs, but at-rest password hashing requires a coordinated plugin/API change and is not safely achievable from the bot archive alone.
- `/restart` sends SIGTERM; it works only if the hosting platform is configured to restart the service after process exit (Railway normally supervises the process). It cannot force a restart on an unmanaged host.
- Back up the SQLite volume before deploying. Run one staging test for login, password, ban, unban, ticket replies, and restart.

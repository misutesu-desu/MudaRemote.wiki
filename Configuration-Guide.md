## 🟢 Connection

Settings for connecting the bot to Discord and basic setup.

*   **Discord Token** (`token`): Your Discord account token. Used to log in as a self-bot. **Never share this.**
*   **Channel ID** (`channel_id`): The ID of the Discord channel the bot operates in. Right-click a channel → Copy Channel ID (requires Developer Mode).
*   **Command Channel ID** (`command_channel_id`): Send non-roll commands (`$tu`, `$daily`, `$dk`, `$rolls`) to a separate channel to keep the main roll channel clean. Leave empty to use the main channel for everything.
*   **Self-Bot Prefix** (`prefix`): The self-bot's own command prefix. Set to something you'll never type, like `"/////////////"`.
*   **Mudae Prefix** (`mudae_prefix`): The prefix your server's Mudae bot uses. Usually `$`.
*   **Roll Command** (`roll_command`): Which Mudae roll command to use (`wa`, `ha`, `ma`, `wg`, etc.).
*   **Autostart on Boot** (`autostart`): Create a Windows Startup shortcut so this preset runs automatically when the PC boots.

---

## 🎲 Rolling

Controls how and when the bot sends roll commands.

*   **Enable Rolling** (`rolling`): Master switch. If off, the bot enters **Ghost Mode** — it never rolls, only watches the channel and snipes from others.
*   **Use Slash Commands** (`use_slash_rolls`): Send rolls as slash commands (`/wa`) instead of text. Gives a +10% kakera bonus. **Note:** When active, a safety limit of 2.0s minimum delay is enforced to prevent API bans.
*   **Delay Between Rolls** (`roll_speed`): Seconds between each roll command. Recommended: `0.4` for text, `2.0` for slash. **Note:** Every roll now includes a micro-randomization jitter (0.05s-0.25s) for stealth.
*   **Internal Check Delay** (`delay_seconds`): Base delay for internal periodic checks after interval. Usually leave at `0`.
*   **Startup Delay** (`start_delay`): Seconds to wait after connecting before the bot does anything. Useful for staggering multiple presets.
*   **Roll Reset Interval** (`roll_interval`): Your server's roll reset interval in minutes. Default: `60`.
*   **Time Rolls to End at Claim Reset** (`time_rolls_to_claim_reset`): Delay rolling so the last roll lands right after your claim resets — gives you a fresh claim for anything good that appears.
*   **Scheduled Roll Times** (`scheduled_roll_times`): Roll at specific times instead of interval loops. Format: `["14:00", "18:30"]` (24h local time, comma-separated). When humanization is enabled, the bot adds a random jitter delay before starting — it never rolls at exactly :00. Leave empty to use the normal interval-based system.

---

## 🔀 Stacked Rolls ($us)

Automatically spend leftover rolls from the previous cycle.

*   **Spend Stacked Rolls Automatically** (`auto_us_enabled`): Send `$us` to use leftover rolls from the last cycle.
*   **Stop When Claim Becomes Available** (`auto_us_stop_on_claim`): Stop spending stacked rolls as soon as a claim right becomes available.
*   **Max Stacked Rolls per Cycle** (`auto_us_limit`): Maximum stacked rolls to spend per cycle. `0` = no limit.
*   **Auto use $mk rolls** (`auto_mk_enabled`): Automatically use `$mk` rolls when available and power is sufficient.

---

## 📅 Daily Rolls ($rolls)

Settings for using the daily rolls granted by the `$rolls` command.

*   **Automatically Use Daily Rolls** (`auto_rolls_enabled`): Automatically send `$rolls` to get fresh rolls when you run out.
*   **Max Daily Roll Uses** (`auto_rolls_limit`): Maximum times to use `$rolls` per interval. `0` = use every time they are available.
*   **Use Daily Rolls for Keys** (`auto_rolls_in_key_mode`): If enabled, the bot will use `$rolls` even when you don't have a claim right (as long as `key_mode` is also on).

---

## 💖 Claiming

Rules for which characters the bot claims.

*   **Min Kakera to Claim** (`min_kakera`): Only auto-claim characters worth at least this much kakera. `0` = claim everything.
*   **Claim Reset Interval** (`claim_interval`): Your server's claim reset interval in minutes. Default: `180`.
*   **Keep Rolling Without a Claim Right** (`key_mode`): Keep rolling even when you have no claim right. Useful for farming keys and kakera passively.
*   **Lurker Strategy** (`lurker_mode`): Enable this to wait until the "Panic Roll" window to start your own rolling sequence. This allows you to snipe from others while preserving your rolls for a guaranteed claim at the end of the cycle.
*   **Panic Roll When No Claim In Snipe Mode** (`panic_roll_minutes`): If you have a claim available and Lurker Strategy is ON, the bot will wait until X minutes before your claim resets to start rolling.

---

## 🎯 Sniping

Controls for claiming characters and clicking kakera — from both your own and others' rolls.

*   **Snipe Characters from Others** (`snipe_mode`): Watch other players' rolls and claim characters that match your wishlist.
*   **Snipe Delay** (`snipe_delay`): Seconds to wait before sniping. A small delay (0.2–2s) looks more natural.
*   **Claim Anything Before Claim Reset Expires** (`snipe_ignore_min_kakera_reset`): If your claim resets within 60 minutes, claim anything to avoid wasting a claim right.
*   **Instantly Claim Good Characters from Own Rolls** (`reactive_snipe_on_own_rolls`): Watch your own rolls in real-time and instantly claim wishlist or high-value characters mid-roll. **Highly recommended.**
*   **Reactive Claim Delay** (`reactive_snipe_delay`): Seconds to wait before reactively claiming your own rolls. `0` = instant.
*   **Snipe by Series Name** (`series_snipe_mode`): Snipe characters based on series name instead of character name.
*   **Series Snipe Delay** (`series_snipe_delay`): Seconds to wait before a series-based snipe.
*   **Snipe High-Value Characters from Others** (`kakera_snipe_mode`): Claim other players' characters if their kakera value exceeds the threshold, even if not on your wishlist.
*   **Min Kakera for Value Sniping** (`kakera_snipe_threshold`): Minimum kakera value for value sniping.
*   **Auto-Click Kakera on Others' Rolls** (`kakera_reaction_snipe_mode`): Automatically click kakera buttons on other players' rolls to earn kakera.
*   **Kakera Click Delay** (`kakera_reaction_snipe_delay`): Seconds to wait before clicking kakera on someone else's roll.
*   **Only Click Chaos Kakera** (`only_chaos`): Only click kakera on characters with 10+ keys (Chaos Kakera). Costs half the normal power.
*   **Only Use $rt on Your Own Rolls** (`rt_only_self_rolls`): Never spend `$rt` to snipe someone else's roll — save it for your own.
*   **Use $rt for Wishlist Even Below Min Kakera** (`rt_ignore_min_kakera_for_wishlist`): Use `$rt` to claim a wishlist character even if it's below your Min Kakera.
*   **Auto $rt After Claim** (`auto_rt_after_claim`): Automatically send `$rt` immediately after a successful claim to reset your timer and keep rolling. Only triggers if more rolls are left and reset isn't naturally near.
*   **MK Kakera Only** (`mk_only`): Ignore all normal kakera buttons. Only click crystals spawned by your own `$mk` rolls. Saves power for your own high-value spawns.
*   **Main Account Wishlist Sync** (`main_account_id`): Set your main account's Discord user ID here. When running on an alt account, the bot will instantly priority-claim any wishlist character rolled by the main account — with near-zero delay. Leave empty to disable.

---

## 📋 Wishlists & Filters

Character lists and user filters.

*   **Character Wishlist** (`wishlist`): Character names to **always** claim regardless of kakera value. Must match Mudae's spelling exactly.
*   **Series Wishlist** (`series_wishlist`): Series names to snipe from. Match is substring-based — "naruto" matches "Naruto Shippuden".
*   **Never Claim These Characters** (`avoid_list`): Character names to **never** claim, even if they pass all other filters.
*   **Only Click Kakera From These Users** (`kakera_reaction_snipe_targets`): Only click kakera on characters from these usernames. Leave empty to click everyone's.
*   **Enable Kakera Farming Loop** (`farm_character_enabled`): Master toggle for the auto-forcedivorce loop.
*   **Kakera Farm Character** (`farm_character`): Name of a high-value character to endlessly farm. The bot will automatically `$forcedivorce` and confirm `y` before rolling, then `$rt` and `$forcedivorce` again after claiming them. Only active when the toggle above is ON.

---

## 😀 Emoji Overrides

Custom emoji lists. Uncheck to use defaults. Check with an empty field to disable.

*   **Claim Emojis** (`claim_emojis`): Emoji the bot treats as claim buttons. Default: heart emojis. Set to empty to disable claiming.
*   **Kakera Emojis** (`kakera_emojis`): Kakera emoji the bot clicks, in priority order.
*   **Chaos Emojis** (`chaos_emojis`): Chaos Kakera emoji (for 10+ key characters).
*   **Sphere Perk Emojis** (`sphere_perk_emojis`): Kakera emoji to click when the Sphere perk is active.
*   **Claim Reaction Emojis** (`randomized_claim_reactions`): When claim buttons are absent and the bot falls back to emoji reactions, it randomly picks from this list instead of always using 💖. Reduces detection. Default: `["💖", "💗", "💘", "❤️", "👍", "🔥"]`.
*   **Kakera Priority Order** (`kakera_priority_order`): Controls which kakera buttons get clicked first when multiple appear. Listed highest priority first. Spheres and `kakeraP` are always forced to max priority regardless of this setting. Default: `["kakeraP", "kakeraC", "kakeraL", "kakeraW", "kakeraR", "kakeraO", "kakeraD", "kakeraY", "kakeraG", "kakeraT", "kakera"]`.

---

## 🛡️ Anti-Detection

Make the bot behave more like a human to avoid suspicion.

*   **Enable Anti-Detection** (`humanization_enabled`): Add random timing jitter and activity checks. **Recommended for long-term use.**
*   **Micro-Randomization:** All interactions (rolling, sniping, clicking, commands) now include invisible timing jitters (0.05s-0.25s) to break any recognizable millisecond patterns.
*   **Snipe Chat Reactions** (`enable_snipe_chat_reactions`): Send a random chat message after successfully sniping a character from someone else. Makes the bot look like a real player reacting to a win.
*   **Snipe Chat Messages** (`snipe_chat_messages`): List of messages to pick from for snipe reactions (e.g. `["omg", "ezz", "lucky"]`).
*   **Random Extra Wait After Reset** (`humanization_window_minutes`): After a reset, wait a random 0 to N extra minutes before the next cycle. Higher = more human-like but slower.
*   **Wait for Channel Silence** (`humanization_inactivity_seconds`): Wait until the channel has been quiet for this many seconds before rolling.
*   **Sleep Hours** (`inactive_hours`): Time ranges (24h local time) when the bot goes fully silent. Format: `[[start, end], ...]`. Example: `[[1, 7]]` = sleep 1 AM–7 AM. Supports overnight ranges like `[[23, 7]]`.
*   **Kakera Click Delay on Own Rolls** (`reactive_kakera_delay_range`): Random delay range (e.g. `[0.3, 1.0]`) when clicking kakera on your own rolls. Adds natural variance.

---

## ⚙️ Advanced

Power management, startup behavior, and diagnostics.

*   **Auto $dk When Power Runs Low** (`dk_power_management`): Automatically send `$dk` when your Kakera Power drops below what a reaction costs. If `only_chaos` is active, the expected cost is halved automatically.
*   **Master Auto $dk Toggle** (`auto_dk_enabled`): Global switch for all automatic `$dk` usage.
*   **Only Click Kakera on Perk 5 Characters** (`op_perk_5_only`): Inspect characters for maxed `$op` perks (Spheres). If not present, the bot skips the kakera button to save power.
*   **Maximum DK Power** (`max_dk_power`): Your account's maximum Kakera Reaction Power percentage. Late-game users with power upgrades should set this to their actual max (e.g. `320`). The bot uses this to cap regeneration and `$dk` restores correctly. Default: `100`.
*   **Skip Startup Commands** (`skip_initial_commands`): On startup, only send `$tu` — skip `$limroul`, `$dk`, and `$daily`. Useful for minimal bot footprint.
*   **Min Power per Kakera** (`kakera_power_thresholds`): Per-emoji minimum power requirements (e.g. `{"kakeraY": 80, "chaos_kakeraY": 50}`). The bot skips the emoji if your power is below the threshold.
*   **Debug Mode** (`debug_mode`): Log every incoming roll to the console. Useful for troubleshooting.
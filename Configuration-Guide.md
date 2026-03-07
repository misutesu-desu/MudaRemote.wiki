### 🟢 1. Core Identification & Connectivity
*   **`token`**: Your Discord Account Token. This is used to log in as a self-bot. **Warning:** Self-botting violates Discord's Terms of Service — use at your own risk. Never share your token publicly.
*   **`channel_id`**: The numeric ID of the Discord text channel where the bot will operate. Right-click a channel and select "Copy Channel ID" (Developer Mode must be enabled in Discord settings).
*   **`prefix`**: The command prefix for the self-bot itself (not Mudae). Set this to something you'll never accidentally type, like `"/////////////"`. It is only used internally.
*   **`mudae_prefix`**: The prefix your server's Mudae bot responds to. Most servers use `$`, but some customize it to `!`, `.`, etc.
*   **`roll_command`**: The Mudae roll command to use. Common values: `wa` (WAIFU), `ha` (HUSBANDO), `ma` (married), `wg` (game), `hg`, `mg`. Must match the command configured in your server.
*   **`use_slash_rolls`**: (Boolean) If `true`, the bot sends rolls as Discord Slash Commands (`/wa`, `/ha`, etc.) instead of text commands. Slash commands grant a **+10% kakera bonus** from Mudae. **Important:** Requires a higher `roll_speed` (2.0+ seconds recommended) to avoid Discord rate limits. If slash fails repeatedly, the bot will NOT fall back to text — it stays silent for stealth.

### 🟡 2. Rolling & Timing Logic
*   **`rolling`**: (Boolean) Master switch for rolling. If `false`, the bot enters **Snipe-Only (Ghost) Mode** — it will never send roll commands, only passively monitor the channel and snipe characters/kakera from others' rolls. Ideal for stealth setups.
*   **`roll_speed`**: Delay in seconds between each individual roll command. Lower values roll faster but risk rate limits. Recommended: `0.4` for text, `1.2`–`2.0` for slash. The bot enforces a minimum of `0.2s` for slash.
*   **`start_delay`**: Number of seconds to wait after the bot connects to Discord before it begins any actions. Useful to stagger multiple presets or avoid suspicion on login.
*   **`delay_seconds`**: Base delay (in seconds) used for internal periodic status checks and fallback wait calculations. Can usually be left at `0`.
*   **`time_rolls_to_claim_reset`**: (Boolean, Advanced) If `true`, the bot calculates your claim reset time and deliberately delays its rolling session so the last roll finishes right *after* the reset. This way, if a valuable character appears, you get a fresh claim right instead of needing `$rt`. Especially effective when combined with `reactive_snipe_on_own_rolls`.
*   **`skip_initial_commands`**: (Boolean) If `true`, the bot skips sending `$limroul`, `$dk`, and `$daily` on startup — it only sends `$tu` to check status. Useful for accounts that don't need daily setup or when minimizing bot footprint.
*   **`claim_interval`**: The claim reset interval of your server, in minutes. Default: `180` (3 hours). This is used for local timer calculations so the bot doesn't need to send `$tu` after every claim. Only change this if your server has a custom interval.
*   **`roll_interval`**: The roll reset interval of your server, in minutes. Default: `60` (1 hour). Same purpose as `claim_interval` — used for local scheduling.

### 🔴 3. Claiming & Sniping (Characters)
*   **`min_kakera`**: The minimum kakera value a character must have for the bot to auto-claim it. Characters below this threshold are ignored (unless they're on your wishlist). Set to `0` to claim everything.
*   **`wishlist`**: A list of character names (case-insensitive). The bot will **always** try to claim these characters regardless of their kakera value. Example: `["rem", "makima", "zero two"]`. Names must match exactly how Mudae displays them.
*   **`avoid_list`**: (Anti-Wishlist) A list of character names the bot will **never** claim under any circumstance — even if they exceed `min_kakera` or appear on your `wishlist`. Useful to block characters you don't want cluttering your harem.
*   **`snipe_mode`**: (Boolean) If `true`, the bot monitors rolls made by **other users** and attempts to claim characters that match your `wishlist`. This is passive sniping — it watches all Mudae messages in the channel.
*   **`snipe_delay`**: Delay in seconds before sniping another user's character. A small delay (0.2–2s) helps avoid looking suspicious. Set to `0` for instant sniping (higher detection risk).
*   **`snipe_ignore_min_kakera_reset`**: (Boolean) If `true` and your claim resets within 60 minutes, the bot will claim *any* character (ignoring `min_kakera`) to avoid wasting a claim right. A "use it or lose it" mode.
*   **`series_snipe_mode`**: (Boolean) If `true`, the bot snipes characters based on their **series name** rather than individual character names. Works with `series_wishlist`.
*   **`series_wishlist`**: A list of anime/game series names. The bot will snipe any character from these series. Example: `["chainsaw man", "re:zero", "jujutsu kaisen"]`. The match is substring-based, so `"naruto"` matches "Naruto Shippuden" too.
*   **`series_snipe_delay`**: Delay in seconds specifically for series-based snipes. Can be different from the regular `snipe_delay`.
*   **`reactive_snipe_on_own_rolls`**: (Boolean) If `true`, the bot watches its **own** rolls in real-time. If a wishlist or high-value character appears mid-roll, it immediately clicks the claim button without waiting for the full roll sequence to finish. Highly recommended — this is your fastest claim method.
*   **`reactive_snipe_delay`**: Delay in seconds before reactively claiming during your own rolls. Set to `0` for instant reaction; increase slightly (0.1–0.5) for a more human appearance.

### 💎 4. Kakera & Power Management
*   **`kakera_reaction_snipe_mode`**: (Boolean) If `true`, the bot automatically clicks kakera buttons on **other users'** character rolls to earn kakera currency. This works independently from character claiming.
*   **`kakera_reaction_snipe_delay`**: Delay in seconds before clicking a kakera button on someone else's roll. Helps avoid suspicion.
*   **`kakera_reaction_snipe_targets`**: A list of Discord usernames (lowercase). If populated, the bot will **only** click kakera on rolls from these specific users. If empty (`[]`), it clicks everyone's kakera. Useful to only snipe from friends/alts.
*   **`dk_power_management`**: (Boolean) If `true`, the bot monitors your Kakera Power percentage via `$tu`. When your power drops below the cost of a single reaction, it automatically sends `$dk` to consume a DK item and restore power. This maximizes your DK item efficiency — it only uses one when truly needed.
*   **`only_chaos`**: (Boolean) If `true`, the bot only clicks kakera buttons on characters that have **10+ keys** (Chaos Kakera). Chaos kakera consumes half the normal power cost, making this an efficient farming strategy.
*   **`kakera_snipe_mode`**: (Boolean) Enables **Value Sniping** — the bot will claim characters rolled by others if their kakera value exceeds `kakera_snipe_threshold`, even if they're not on your wishlist. A way to passively build a high-value harem.
*   **`kakera_snipe_threshold`**: The minimum kakera value required for Value Sniping. Only used when `kakera_snipe_mode` is `true`. Example: `400` means only snipe characters worth 400+ kakera.
*   **`reactive_kakera_delay_range`**: A list of two numbers (e.g., `[0.3, 1.0]`). When the bot clicks a kakera button on its **own** rolls, it picks a random delay within this range. This adds natural variance to your click timing. The first number is the minimum delay, the second is the maximum.
*   **`kakera_power_thresholds`**: A dictionary Mapping kakera emojis to minimum power requirements. Example: `{"kakeraY": 80, "kakeraO": 90}`. The bot will only click the specified kakera if your current power is at or above the threshold. Helps save power for higher tier kakera.

### 🛡️ 5. Humanization & Anti-Detection
*   **`humanization_enabled`**: (Boolean) Master switch for humanization features. When `true`, the bot adds random jitter to its timing, checks for channel activity before rolling, and generally behaves more like a human player. **Strongly recommended** for long-term use.
*   **`humanization_window_minutes`**: After a reset timer expires, the bot waits a random number of minutes between `0` and this value before starting its next cycle. Example: `40` means the bot could wait anywhere from 0 to 40 extra minutes after a reset. Higher values = more human-like but slower.
*   **`humanization_inactivity_seconds`**: Before rolling, the bot checks the channel's last message timestamp. If someone posted within this many seconds, it waits until the channel has been "quiet" for this duration. Prevents the bot from rolling immediately after other users talk (which looks suspicious). Example: `180` (wait until 3 minutes of silence).
*   **`inactive_hours`**: A list of time ranges (in **local 24-hour format**) during which the bot goes **completely silent** — no rolling, no sniping, no commands, no kakera clicks. This simulates a human sleep schedule or offline periods. Format: `[[start_hour, end_hour], ...]`. Supports overnight ranges.
    *   Example: `[[1, 7]]` → Bot sleeps from 1:00 AM to 7:00 AM local time.
    *   Example: `[[23, 7], [14, 15]]` → Bot sleeps from 11 PM to 7 AM and again from 2 PM to 3 PM.
    *   If omitted or empty (`[]`), the bot is always active.

### ⚙️ 6. Technical & Customization
*   **`key_mode`**: (Boolean) If `true`, the bot rolls even when you have **no claim right available**. This is used to farm keys and kakera passively. The bot still clicks kakera buttons but won't attempt to claim characters unless a claim right or `$rt` becomes available.
*   **`rt_ignore_min_kakera_for_wishlist`**: (Boolean) If `true`, the bot will use `$rt` (Reset Timer) to claim a **wishlist** character even if their kakera value is below your `min_kakera`. Because wishlist characters are rare, this ensures you never miss one due to a value filter.
*   **`rt_only_self_rolls`**: (Boolean) If `true`, the bot will **never** use `$rt` to snipe another user's roll — it saves the RT exclusively for your own rolls. This prevents accidentally burning your RT on someone else's character and preserves it for when you roll something valuable yourself.
*   **`claim_emojis`**: Custom list of emoji names/characters that the bot recognizes as "claim" buttons. Default: `["💖", "💗", "💘", "❤️", "💓", "💕", "♥️"]`. If set to `null` (or omitted), defaults are used. If set to an empty list `[]`, the bot won't click any claim buttons.
*   **`kakera_emojis`**: Custom list of Mudae kakera emoji names the bot should click. Default: `["kakeraY", "kakeraO", "kakeraR", "kakeraW", "kakeraL", "kakeraP", "kakeraD", "kakeraC"]`. The bot clicks these in priority order: **P (free) > C > L > W > R > O > D > Y > G > T > kakera**. Sphere emojis are always clicked with maximum priority and consume no power.
*   **`chaos_emojis`**: Custom list of Chaos Kakera emoji names (for characters with 10+ keys). Same format as `kakera_emojis`. Chaos reactions consume **half** the normal power cost.
*   **`autostart`**: (Boolean) If `true`, the preset adds a shortcut in your Windows Startup folder, allowing the bot to run automatically in the background when the PC boots up.
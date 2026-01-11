### 🟢 1. Core Identification & Connectivity
*   **`token`**: Your Discord Account Token. **Warning:** Use a self-bot at your own risk; it violates Discord's ToS.
*   **`channel_id`**: The ID of the text channel where the bot will roll and monitor messages.
*   **`prefix`**: The prefix for the trigger selfbot (not Mudae) just set ///////.
*   **`mudae_prefix`**: The prefix used by the Mudae bot in your server (usually `$`).
*   **`roll_command`**: The specific roll command to use (e.g., `wa`, `ha`, `wg`, `ma`).
*   **`use_slash_rolls`**: (Boolean) If `true`, uses Discord Slash Commands (`/wa`). This is safer and often provides a +10% kakera bonus. Set `roll_speed` 2 or above when enabling slash commands.

### 🟡 2. Rolling & Timing Logic
*   **`rolling`**: (Boolean) If `false`, the bot will only snipe and won't spend its own rolls.
*   **`roll_speed`**: Delay in seconds between each individual roll (e.g., `0.4`).
*   **`start_delay`**: How many seconds to wait after the script starts before taking action.
*   **`time_rolls_to_claim_reset`**: **(Advanced)** If `true`, the bot calculates when your claim reset happens. It will wait until the very last minutes of your cooldown to start rolling, ensuring you have a claim ready when a good character appears.
*   **`skip_initial_commands`**: If `true`, the bot won't send `$limroul`, `$dk`, or `$daily` on startup, only `$tu`.

### 🔴 3. Claiming & Sniping (Characters)
*   **`min_kakera`**: The minimum value a character must have for the bot to claim it automatically.
*   **`wishlist`**: A list of character names. The bot will always try to claim these regardless of value.
*   **`snipe_mode`**: (Boolean) If `true`, the bot "steals" characters rolled by **other users** if they are in your `wishlist`.
*   **`snipe_delay`**: Delay in seconds before sniping a character from someone else (to look more human).
*   **`snipe_ignore_min_kakera_reset`**: If `true`, and your claim reset is <60 mins away, the bot will claim *any* character (0 value) just to use the claim before it's wasted.
*   **`series_snipe_mode`**: (Boolean) If `true`, snipes characters based on the series they belong to.
*   **`series_wishlist`**: A list of Series names (e.g., ["Naruto", "Marvel"]).
*   **`reactive_snipe_on_own_rolls`**: (Boolean) If `true`, the bot will click the claim button immediately if a wishlist/high-value character appears during its own rolling sequence.

### 💎 4. Kakera & Power Management
*   **`kakera_reaction_snipe_mode`**: (Boolean) Automatically clicks others' Kakera buttons to earn kakera.
*   **`kakera_reaction_snipe_delay`**: Delay before clicking a Kakera reaction.
*   **`kakera_reaction_snipe_targets`**: List of usernames. If empty, it clicks everyone's kakera. If populated, it only snipes kakera from these specific users (useful for alts).
*   **`dk_power_management`**: (Boolean) If `true`, the bot monitors your Kakera Power. It will only send the `$dk` command if your power is too low to react to a kakera reaction, maximizing efficiency.
*   **`only_chaos`**: (Boolean) If `true`, the bot only reacts to Kakera on characters that have 10+ keys (Chaos Key).
*   **`kakera_snipe_threshold`**: Minimum value of a character for the bot to consider it a "Value Snipe" even if not on wishlist.

### 🛡️ 5. Humanization & Anti-Ban
*   **`humanization_enabled`**: (Boolean) Enables "jitter" and random delays to mimic human behavior.
*   **`humanization_window_minutes`**: After a reset, the bot will wait a random number of minutes (between 0 and this value) before starting.
*   **`humanization_inactivity_seconds`**: The bot waits for the channel to be "quiet" for this many seconds before rolling, so it doesn't interrupt active chatters.

### ⚙️ 6. Technical / Customization
*   **`key_mode`**: (Boolean) If `true`, the bot rolls solely to farm keys (it won't care about claim rights as much).
*   **`rt_ignore_min_kakera_for_wishlist`**: If `true`, the bot will use a `$rt` (Reset Timer) on a wishlist character even if they are worth 0 kakera.
*   **`claim_emojis`**: Custom list of emoji names the bot looks for to click and claim (e.g., `["💖", "heart"]`).
*   **`kakera_emojis`**: Custom list of Kakera emoji names to track.

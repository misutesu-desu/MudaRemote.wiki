### 🟢 1. Core Identification & Connectivity
*   **`token`**: Your Discord Account Token. **Warning:** Use a self-bot at your own risk; it violates Discord's ToS.
*   **`channel_id`**: The ID of the text channel where the bot will roll and monitor messages.
*   **`prefix`**: The prefix for the trigger selfbot (not Mudae). Usually something like `//`.
*   **`mudae_prefix`**: The prefix used by the Mudae bot in your server (usually `$`).
*   **`roll_command`**: The specific roll command to use (e.g., `wa`, `ha`, `wg`, `ma`).
*   **`use_slash_rolls`**: (Boolean) If `true`, uses Discord Slash Commands (`/wa`). This provides a +10% kakera bonus. **Note:** Requires a high `roll_speed` (2.0+) to avoid rate limits.

### 🟡 2. Rolling & Timing Logic
*   **`rolling`**: (Boolean) If `false`, the bot will only snipe and won't spend its own rolls.
*   **`roll_speed`**: Delay in seconds between each individual roll (e.g., `0.4`).
*   **`start_delay`**: How many seconds to wait after the script starts before taking action.
*   **`time_rolls_to_claim_reset`**: (Advanced) If `true`, the bot calculates your claim reset time. It will delay your rolling session so that it finishes exactly when your claim resets, ensuring you don't "waste" a claim right before a reset happens.
*   **`skip_initial_commands`**: If `true`, the bot won't send `$limroul`, `$dk`, or `$daily` on startup, only `$tu`.
*   **`delay_seconds`**: (Internal) Base delay used for periodic status checks.
*   **`claim_interval`**: (Manual Override) The base claim reset interval of your server in minutes (Default: `180`). Used for local state calculation when minimized $tu mode is active.
*   **`roll_interval`**: (Manual Override) The base roll reset interval of your server in minutes (Default: `60`).

### 🔴 3. Claiming & Sniping (Characters)
*   **`min_kakera`**: The minimum value a character must have for the bot to claim it automatically.
*   **`wishlist`**: A list of character names. The bot will always try to claim these regardless of value.
*   **`avoid_list`**: (Anti-Wishlist) A list of character names the bot will **never** claim, even if they are high value or on your wishlist.
*   **`snipe_mode`**: (Boolean) If `true`, the bot snipes characters rolled by **other users** if they are in your `wishlist`.
*   **`snipe_delay`**: Delay in seconds before sniping a character from someone else (to look more human).
*   **`snipe_ignore_min_kakera_reset`**: If `true`, and your claim reset is <60 mins away, the bot will claim *any* character (0 value) just to ensure the claim isn't wasted.
*   **`series_snipe_mode`**: (Boolean) If `true`, snipes characters based on the series they belong to.
*   **`series_wishlist`**: A list of Series names (e.g., `["Naruto", "Marvel"]`).
*   **`series_snipe_delay`**: Specific delay in seconds for series-based snipes.
*   **`reactive_snipe_on_own_rolls`**: (Boolean) If `true`, the bot will click the claim button immediately if a wishlist/high-value character appears during its own rolling sequence.
*   **`reactive_snipe_delay`**: The delay (in seconds) applied specifically to your own rolls before clicking the claim button.

### 💎 4. Kakera & Power Management
*   **`kakera_reaction_snipe_mode`**: (Boolean) Automatically clicks others' Kakera buttons to earn currency.
*   **`kakera_reaction_snipe_delay`**: Delay before clicking a Kakera reaction.
*   **`kakera_reaction_snipe_targets`**: List of Discord usernames. If empty, it clicks everyone's kakera. If populated, it only snipes from these specific users.
*   **`dk_power_management`**: (Boolean) If `true`, the bot monitors your Kakera Power. It will only send the `$dk` command if your power is too low to react to a kakera reaction, maximizing your stock usage.
*   **`only_chaos`**: (Boolean) If `true`, the bot only reacts to Kakera on characters that have 10+ keys (Chaos Key).
*   **`kakera_snipe_mode`**: (Boolean) Enables "Value Sniping"—claiming other people's rolls if they exceed a certain kakera value.
*   **`kakera_snipe_threshold`**: The minimum kakera value required for the bot to "Value Snipe" a character not on your wishlist.
*   **`reactive_kakera_delay_range`**: A list of two numbers (e.g., `[0.3, 1.0]`). The bot will pick a random delay within this range before clicking a Kakera button on your own rolls to look more human.

### 🛡️ 5. Humanization & Anti-Ban
*   **`humanization_enabled`**: (Boolean) Enables "jitter" and random delays to mimic human behavior.
*   **`humanization_window_minutes`**: After a reset, the bot will wait a random number of minutes (between 0 and this value) before starting its cycle.
*   **`humanization_inactivity_seconds`**: The bot waits for the channel to be "quiet" (no messages) for this many seconds before rolling.

### ⚙️ 6. Technical / Customization
*   **`key_mode`**: (Boolean) If `true`, the bot focuses on farming keys. It will roll even if you don't have a claim right available.
*   **`rt_ignore_min_kakera_for_wishlist`**: If `true`, the bot will use your `$rt` (Reset Timer) on a wishlist character even if they are worth less than your `min_kakera`.
*   **`rt_only_self_rolls`**: (Boolean) If `true`, the bot will **never** use your `$rt` to snipe someone else's character. It will save the RT only for your own rolls.
*   **`claim_emojis`**: Custom list of emoji names for claiming (e.g., `["💖", "💗", "💘"]`).
*   **`kakera_emojis`**: Custom list of standard Kakera emoji names the bot should click.
*   **`chaos_emojis`**: Custom list of Chaos Kakera emoji names the bot should click (when keys are 10+).
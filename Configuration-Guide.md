# ⚙️ Configuration Guide (`presets.json`)

MudaRemote uses a JSON-based configuration. Below is a detailed breakdown of what each setting does.

## 🧠 Core Logic
*   `rolling`: (true/false) If set to `false`, the bot won't roll but will still snipe characters and kakera from others.
*   `time_rolls_to_claim_reset`: **(Unique Feature)** If true, the bot calculates the time until your next claim reset. It holds your rolls and starts rolling only minutes before the reset to ensure you don't waste rolls while on cooldown.
*   `use_slash_rolls`: Uses `/wa` instead of `$wa`. Highly recommended to avoid detection and get bonus rolls from Mudae.

## 🎯 Sniping & Claims
*   `min_kakera`: The minimum value a character must have for the bot to automatically claim it during YOUR rolls.
*   `snipe_mode`: When active, the bot monitors the channel and steals characters from other people's rolls if they are in your `wishlist`.
*   `snipe_ignore_min_kakera_reset`: If the claim reset is less than 60 minutes away and you still have a claim right, the bot will claim ANY character (0+ value) to not waste the claim.

## 💎 Kakera & RT Logic
*   `kakera_reaction_snipe_mode`: Automatically clicks kakera buttons on any message.
*   `kakera_reaction_snipe_targets`: A list of usernames. If you only want to take kakera from your own alt accounts, put their usernames here.
*   `dk_power_management`: Automatically manages `$dk` usage. It only uses a daily kakera item if your power is too low to react to a crystal.
*   `rt_ignore_min_kakera_for_wishlist`: If true, the bot will use your `$rt` (Reset Timer) for a wishlist character even if their value is below `min_kakera`.

## 🛡️ Safety & Anti-Ban
*   `humanization_enabled`: Adds random delays (jitter) between actions so the bot doesn't act like a machine.
*   `humanization_window_minutes`: Adds a random wait of 0 to X minutes after a reset before starting to roll.
*   `humanization_inactivity_seconds`: The bot waits for the channel to be "quiet" for X seconds before it starts rolling, simulating a polite user.
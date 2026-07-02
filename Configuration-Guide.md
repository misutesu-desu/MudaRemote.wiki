# 🟢 1. Connection (Connecting to Discord)
*   **token**: Your secret Discord account password token (NEVER share this).
*   **channel_id**: The ID of the Discord channel where the bot rolls.
*   **command_channel_id**: Optional channel to type $tu, $daily, and $dk commands to keep rolling channel clean.
*   **prefix**: The command prefix to control this bot (e.g., !).
*   **mudae_prefix**: The prefix Mudae uses in your server (usually $).
*   **roll_command**: The rolling command to spam (wa, ha, ma, wg).
*   **autostart**: Makes the bot launch automatically when your computer turns on.

---

# 🎲 2. Rolling (Rolling Controls)
*   **rolling**: Master switch. True = types rolls. False = silently watches chat and snipes.
*   **use_slash_rolls**: Uses slash commands (/wa) instead of text ($wa) for +10% Kakera bonus.
*   **roll_speed**: How many seconds to wait between each roll.
*   **delay_seconds**: Additional resting time before processing.
*   **start_delay**: Seconds to wait at startup so multiple bots don't type at the same time.
*   **roll_interval**: How often Mudae rolls reset (usually 60 minutes).
*   **time_rolls_to_claim_reset**: Waits and finishes rolls right before your claim reset.
*   **scheduled_roll_times**: Makes the bot roll at exact times (e.g., ["14:00", "18:30"]) instead of every hour.

---

# 🔀 3. Stacked Rolls ($us) & Extra Rolls ($mk)
*   **auto_us_enabled**: Automatically spends your saved rolls ($us).
*   **auto_us_stop_on_claim**: Stops spending $us rolls immediately after claiming a character.
*   **auto_us_limit**: Maximum $us rolls allowed to use at once (0 = use all).
*   **bulk_us_enabled**: Pulls all saved rolls at once instead of waiting.
*   **auto_mk_enabled**: Automatically rolls $mk when power is high.
*   **mk_bypass_power_check**: Uses $mk rolls even if your reaction power is low.

---

# 📅 4. Daily Rolls ($rolls)
*   **auto_rolls_enabled**: Automatically uses $rolls when your normal rolls run out.
*   **auto_rolls_limit**: Maximum daily roll uses per hour (0 = unlimited).
*   **auto_rolls_only_claim_hour**: Only uses $rolls when there is less than 1 hour remaining until your claim resets.
*   **auto_rolls_in_key_mode**: Uses $rolls in key farming mode even if you cannot claim.

---

# 💖 5. Claiming Rules
*   **min_kakera**: Minimum value to claim a character. (0 = claims everything).
*   **claim_interval**: How often claim rights refresh (usually 180 minutes).
*   **max_claim_rank**: Claims any character with a claim rank better than this (0 = disabled).
*   **max_like_rank**: Claims any character with a like rank better than this (0 = disabled).
*   **key_mode**: Keeps rolling for keys/crystals even when you cannot claim anyone.
*   **lurker_mode**: Waits silently for other players to roll first, then does its own rolls at the very end.
*   **panic_roll_minutes**: Minutes left before reset to dump your rolls in Lurker Mode.
*   **enable_hybrid_panic_claim**: If a high-value character appears in the last claim hour, the bot stops rolling and claims them instantly without waiting.
*   **hybrid_panic_instant_claim_min_kakera**: Min value needed to claim instantly during panic hour.
*   **hybrid_panic_instant_claim_max_rank**: Max rank needed to claim instantly during panic hour.
*   **claim_rounds_thresholds**: Hourly custom overrides for claiming limits (advanced).

---

# 🎯 6. Sniping & Stealing
*   **snipe_mode**: Steals wishlist characters rolled by other players.
*   **snipe_delay**: Seconds to wait before stealing someone else's roll.
*   **snipe_ignore_min_kakera_reset**: During the last hour before reset, it ignores your `min_kakera` limit to claim the best character available.
*   **snipe_channels**: Specific channel IDs to monitor for sniping.
*   **reactive_snipe_on_own_rolls**: Instantly claims desired characters from your own rolls mid-roll.
*   **reactive_snipe_delay**: Delay in seconds before claiming your own rolls.
*   **series_snipe_mode**: Steals characters belonging to specific shows on your Series Wishlist.
*   **series_snipe_delay**: Seconds to wait before series sniping.
*   **kakera_snipe_mode**: Steals characters from others simply because they are expensive.
*   **kakera_snipe_threshold**: Minimum value needed to steal a character from others.
*   **kakera_reaction_snipe_mode**: Automatically clicks crystals on other players' rolls.
*   **kakera_reaction_snipe_delay**: Delay in seconds before clicking others' crystals.
*   **only_chaos**: Only clicks crystals that cost half-power (characters with 10+ keys).
*   **mk_only**: Only clicks crystals spawned by your own $mk rolls.
*   **rt_only_self_rolls**: Saves your $rt command to only reset claims on your own rolls.
*   **rt_ignore_min_kakera_for_wishlist**: Uses $rt for wishlist characters even if their value is low.
*   **auto_rt_after_claim**: Instantly types $rt to reset your claim right after a successful claim.
*   **main_account_id**: Instantly claims wanted rolls made by your Main Account ID (useful for alts).

---

# 📋 7. Wishlists & Filters
*   **wishlist**: Names of characters to auto-claim.
*   **series_wishlist**: Names of anime/games to auto-claim.
*   **avoid_list**: Characters the bot will NEVER claim.
*   **kakera_reaction_snipe_targets**: Only steals crystals from these specific user IDs (leave blank for all).
*   **farm_character_enabled**: Enables the end-game loop to endlessly divorce and claim a character.
*   **farm_character**: The character name for the farming loop.
*   **auto_divorce_enabled**: Divorces low-value or blacklisted series characters right after claim.
*   **auto_divorce_max_kakera**: Divorce threshold value (anything higher is kept).
*   **auto_divorce_series**: Specific shows where characters are divorced immediately.

---

# 😀 8. Emojis & Customizations
*   **claim_emojis**: Heart emoji names to click for claims.
*   **kakera_emojis**: Normal crystal emoji names to click.
*   **chaos_emojis**: Crystal emoji names to click on 10+ key cards.
*   **sphere_perk_emojis**: Crystal emoji names to click on perk discounted cards.
*   **randomized_claim_reactions**: Custom emojis to react with for claims when buttons are missing.
*   **kakera_priority_order**: Priority list of crystal colors (clicks high priority colors first).
*   **sphere_click_targets**: Special sphere emojis allowed to click (spG, spY, spO, etc.).

---

# 🛡️ 9. Anti-Detection (Stealth)
*   **humanization_enabled**: Randomizes action delays to make the bot look like a human.
*   **humanization_window_minutes**: Waits a random amount of minutes after hourly reset before rolling.
*   **humanization_inactivity_seconds**: Waits for chat silence (no messages) before starting rolls.
*   **inactive_hours**: Hours when the bot sleeps and does nothing (e.g., [[1, 7]] to sleep 1am - 7am).
*   **reactive_kakera_delay_range**: Random delay range before clicking crystals on your own rolls.
*   **enable_snipe_chat_reactions**: Types a message in chat after successfully stealing a character.
*   **snipe_chat_messages**: List of messages to randomly pick from when chatting after a steal.
*   **persistent_stagger_seconds**: Automated offset delay between multiple accounts to prevent bans.

---

# ⚙️ 10. Advanced & Refills
*   **auto_dk_enabled**: Automatically types $dk when ready.
*   **dk_power_management**: Types $dk when your reaction power drops below click costs.
*   **auto_p_enabled**: Automatically types $p when ready.
*   **max_dk_power**: Your upgraded maximum reaction power limit (default is 100).
*   **skip_initial_commands**: Skips sending $limroul and initial commands on startup.
*   **op_perk_5_only**: Only clicks crystals on characters with Perk 5 active.
*   **kakera_power_thresholds**: Power requirements before clicking specific colors (e.g. kakeraY:80).
*   **debug_mode**: Activates deep technical console logging for troubleshooting.
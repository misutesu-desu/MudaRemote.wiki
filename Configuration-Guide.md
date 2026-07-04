# 🟢 1. Connection (Connecting to Discord)
*   **Discord Account Token** (`token`): Your secret Discord account password token (NEVER share this).
*   **Discord Channel ID** (`channel_id`): The ID of the Discord channel where the bot rolls.
*   **Command Channel ID** (`command_channel_id`): Optional channel to type $tu, $daily, and $dk commands to keep rolling channel clean.
*   **Self-Bot Prefix** (`prefix`): The command prefix to control this bot (e.g., !).
*   **Mudae Game Prefix** (`mudae_prefix`): The prefix Mudae uses in your server (usually $).
*   **Roll Type** (`roll_command`): The rolling command to spam (wa, ha, ma, wg).
*   **Wait Time Before Checking Commands** (`delay_seconds`): Additional resting time before processing.
*   **Wait Before Starting** (`start_delay`): Seconds to wait at startup so multiple bots don't type at the same time.
*   **Start with Windows** (`autostart`): Makes the bot launch automatically when your computer turns on.

---

# 🎲 2. Rolling (Rolling Controls)
*   **Rolling Enabled** (`rolling`): Master switch. True = types rolls. False = silently watches chat and snipes.
*   **Use /slash commands** (`use_slash_rolls`): Uses slash commands (/wa) instead of text ($wa) for +10% Kakera bonus.
*   **Rolling Speed** (`roll_speed`): How many seconds to wait between each roll.
*   **Roll Timer** (`roll_interval`): How often Mudae rolls reset (usually 60 minutes).
*   **Smart Timing** (`time_rolls_to_claim_reset`): Waits and finishes rolls right before your claim reset.
*   **Scheduled Roll Times** (`scheduled_roll_times`): Makes the bot roll at exact times (e.g., ["14:00", "18:30"]) instead of every hour.

---

# 🔀 3. Stacked Rolls ($us) & Extra Rolls ($mk)
*   **Automatically Use Saved Rolls ($us)** (`auto_us_enabled`): Automatically spends your saved rolls ($us).
*   **Save Rolls (Stop using $us after claim)** (`auto_us_stop_on_claim`): Stops spending $us rolls immediately after claiming a character.
*   **Maximum Saved Rolls to Use per Hour** (`auto_us_limit`): Maximum $us rolls allowed to use at once (0 = use all).
*   **Bulk US Mode** (`bulk_us_enabled`): Pulls all saved rolls at once instead of waiting.
*   **Automatically Use Extra Kakera Rolls ($mk)** (`auto_mk_enabled`): Automatically rolls $mk when power is high.
*   **Force $mk Rolls** (`mk_bypass_power_check`): Uses $mk rolls even if your reaction power is low.

---

# 📅 4. Daily Rolls ($rolls)
*   **Automatically Use Daily Rolls ($rolls)** (`auto_rolls_enabled`): Automatically uses $rolls when your normal rolls run out.
*   **Maximum times to use daily rolls** (`auto_rolls_limit`): Maximum daily roll uses per hour (0 = unlimited).
*   **Only Use Daily Rolls in Claim Hour** (`auto_rolls_only_claim_hour`): Only uses $rolls when there is less than 1 hour remaining until your claim resets.
*   **Use Daily Rolls for Keys** (`auto_rolls_in_key_mode`): Uses $rolls in key farming mode even if you cannot claim.

---

# 💖 5. Claiming Rules
*   **Minimum Value to Claim** (`min_kakera`): Minimum value to claim a character (0 = claims everything).
*   **Claim Timer** (`claim_interval`): How often claim rights refresh (usually 180 minutes).
*   **Maximum Claims Rank Limit** (`max_claim_rank`): Claims any character with a claim rank better than this (0 = disabled).
*   **Maximum Likes Rank Limit** (`max_like_rank`): Claims any character with a like rank better than this (0 = disabled).
*   **Key Farming Mode** (`key_mode`): Keeps rolling for keys/crystals even when you cannot claim anyone.
*   **Lurker Strategy** (`lurker_mode`): Waits silently for other players to roll first, then does its own rolls at the very end.
*   **Panic Roll Start / Panic Roll When No Claim In Snipe Mode** (`panic_roll_minutes`): Minutes left before reset to dump your rolls in Lurker Mode.
*   **Hybrid Smart Panic Claim** (`enable_hybrid_panic_claim`): If a high-value character appears in the last claim hour, the bot stops rolling and claims them instantly without waiting.
*   **Hybrid Instant Claim Min Kakera** (`hybrid_panic_instant_claim_min_kakera`): Min value needed to claim instantly during panic hour.
*   **Hybrid Instant Claim Max Rank Limit** (`hybrid_panic_instant_claim_max_rank`): Max rank needed to claim instantly during panic hour.
*   **Dynamic Cooldown Rounds (Hourly Thresholds)** (`claim_rounds_thresholds`): Hourly custom overrides for claiming limits (advanced).

---

# 🎯 6. Sniping & Stealing
*   **Snipe Characters** (`snipe_mode`): Steals wishlist characters rolled by other players.
*   **Snipe Wait Time** (`snipe_delay`): Seconds to wait before stealing someone else's roll.
*   **Panic Claim (Claim ANY character right before your timer resets)** (`snipe_ignore_min_kakera_reset`): During the last hour before reset, it ignores your `min_kakera` limit to claim the best character available.
*   **Target Snipe Channels** (`snipe_channels`): Specific channel IDs to monitor for sniping.
*   **Instant Self-Claim** (`reactive_snipe_on_own_rolls`): Instantly claims desired characters from your own rolls mid-roll.
*   **Self-Claim Delay** (`reactive_snipe_delay`): Delay in seconds before claiming your own rolls.
*   **Series Sniping** (`series_snipe_mode`): Steals characters belonging to specific shows on your Series Wishlist.
*   **Series Snipe Wait Time** (`series_snipe_delay`): Seconds to wait before series sniping.
*   **Value Sniping** (`kakera_snipe_mode`): Steals characters from others simply because they are expensive.
*   **Minimum Value to Steal** (`kakera_snipe_threshold`): Minimum value needed to steal a character from others.
*   **Auto-Collect Kakera** (`kakera_reaction_snipe_mode`): Automatically clicks crystals on other players' rolls.
*   **Kakera Collection Delay** (`kakera_reaction_snipe_delay`): Delay in seconds before clicking others' crystals.
*   **Chaos Kakera Only** (`only_chaos`): Only clicks crystals that cost half-power (characters with 10+ keys).
*   **MK Kakera Only** (`mk_only`): Only clicks crystals spawned by your own $mk rolls.
*   **Immediate Kakera Click** (`immediate_kakera_click`): Clicks crystals instantly during rolls instead of waiting for all rolls to finish.
*   **Private Restore** (`rt_only_self_rolls`): Saves your $rt command to only reset claims on your own rolls.
*   **Restore for Wishlist** (`rt_ignore_min_kakera_for_wishlist`): Uses $rt for wishlist characters even if their value is low.
*   **Auto $rt After Claim** (`auto_rt_after_claim`): Instantly types $rt to reset your claim right after a successful claim.
*   **Main Account ID** (`main_account_id`): Instantly claims wanted rolls made by your Main Account ID (useful for alts).

---

# 📋 7. Wishlists & Filters
*   **Character Wishlist** (`wishlist`): Names of characters to auto-claim.
*   **Series Wishlist** (`series_wishlist`): Names of anime/games to auto-claim.
*   **Blacklisted Characters** (`avoid_list`): Characters the bot will NEVER claim.
*   **Target User IDs** (`kakera_reaction_snipe_targets`): Only steals crystals from these specific user IDs (leave blank for all).
*   **Enable Kakera Farming Loop** (`farm_character_enabled`): Enables the end-game loop to endlessly divorce and claim a character.
*   **Kakera Farm Character** (`farm_character`): The character name for the farming loop.
*   **Auto-Divorce** (`auto_divorce_enabled`): Divorces low-value or blacklisted series characters right after claim.
*   **Auto-Divorce Kakera Threshold** (`auto_divorce_max_kakera`): Divorce threshold value (anything higher is kept).
*   **Auto-Divorce Series** (`auto_divorce_series`): Specific shows where characters are divorced immediately.

---

# 😀 8. Emojis & Customizations
*   **Claim Emojis** (`claim_emojis`): Heart emoji names to click for claims.
*   **Kakera Emojis** (`kakera_emojis`): Normal crystal emoji names to click.
*   **Chaos Emojis** (`chaos_emojis`): Crystal emoji names to click on 10+ key cards.
*   **Sphere Perk Emojis** (`sphere_perk_emojis`): Crystal emoji names to click on perk discounted cards.
*   **Claim Reaction Emojis** (`randomized_claim_reactions`): Custom emojis to react with for claims when buttons are missing.
*   **Kakera Priority Order** (`kakera_priority_order`): Priority list of crystal colors (clicks high priority colors first).
*   **Target Sphere Emojis** (`sphere_click_targets`): Special sphere emojis allowed to click (spG, spY, spO, etc.).

---

# 🛡️ 9. Anti-Detection (Stealth)
*   **Anti-Ban Stealth** (`humanization_enabled`): Randomizes action delays to make the bot look like a human.
*   **Random Wait Time** (`humanization_window_minutes`): Waits a random amount of minutes after hourly reset before rolling.
*   **Patience** (`humanization_inactivity_seconds`): Waits for chat silence (no messages) before starting rolls.
*   **Bot Sleep Schedule** (`inactive_hours`): Hours when the bot sleeps and does nothing (e.g., [[1, 7]] to sleep 1am - 7am).
*   **Self-Roll Kakera Delay** (`reactive_kakera_delay_range`): Random delay range before clicking crystals on your own rolls.
*   **Snipe Chat Reactions** (`enable_snipe_chat_reactions`): Types a message in chat after successfully stealing a character.
*   **Snipe Chat Messages** (`snipe_chat_messages`): List of messages to randomly pick from when chatting after a steal.
*   *(Automated Staggering)* (`persistent_stagger_seconds`): Automated offset delay between multiple accounts to prevent bans (calculated automatically based on preset name).

---

# ⚙️ 10. Advanced & Refills
*   **Auto $dk** (`auto_dk_enabled`): Automatically types $dk when ready.
*   **Smart Power Refill** (`dk_power_management`): Types $dk when your reaction power drops below click costs.
*   **Auto $p** (`auto_p_enabled`): Automatically claims free pokemon from $p.
*   **Maximum DK Power %** (`max_dk_power`): Your upgraded maximum reaction power limit (default is 100).
*   **Fast Start** (`skip_initial_commands`): Skips sending $limroul and initial commands on startup.
*   **Only Click Kakera on $op (Perk 5) Characters** (`op_perk_5_only`): Only clicks crystals on characters with Perk 5 active.
*   **Min Power per Kakera** (`kakera_power_thresholds`): Power requirements before clicking specific colors (e.g. kakeraY:80).
*   **Expert Logs** (`debug_mode`): Activates deep technical console logging for troubleshooting.
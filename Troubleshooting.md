# 🛠️ Troubleshooting & FAQ

Welcome to the MudaRemote Troubleshooting Guide! If your bot is acting weird, crashing, or ignoring characters, you will likely find the solution here.

---

## 💻 Installation & Startup Errors

### ❌ Error: `pip is not recognized as an internal or external command`
**Cause:** Python was installed without adding it to your system's PATH.
**Solution:** 
1. Reinstall Python.
2. At the very bottom of the installation screen, **make sure to check the box that says "Add Python to PATH"**.
3. Restart your PC or terminal and try the `pip install` command again.

### ❌ Error: `BotBase.__init__() missing 1 required keyword-only argument: 'intents'` OR `Improper token has been passed`
**Cause:** You have the official `discord.py` library installed, which conflicts with `discord.py-self` (required for self-bots). Also, very new Python versions (like 3.14+) can cause compatibility issues.
**Solution:**
1. Open your terminal/CMD and run: `pip uninstall discord.py`
2. Then run: `pip install discord.py-self`
3. *Recommended:* Use **Python 3.9 or 3.10** for maximum stability.

### ❌ Error: The terminal opens and closes instantly when I click "Launch Bot"
**Cause:** There is a hidden error (usually a typo in your JSON or a missing module) causing the bot to crash before you can read the text.
**Solution:** 
Open your bot's folder, click on the address bar at the top, type `cmd`, and press Enter. In the black window that opens, type `python mudae_bot.py`. It will now show you the exact error instead of closing.
*(If it says `ModuleNotFoundError: No module named 'audioop-lts'`, run `pip install audioop-lts`).*

---

## 🎲 Rolling & Claiming Issues

### ❓ The bot ignores my wishlisted characters or fails to claim!
**Cause 1: Mudae Footer is ON.** If you have Mudae's footer setting enabled, the bot cannot properly read the character's data.
**Solution 1:** Go to your server and type `$setfooter off`.
**Cause 2: Wrong Claim Emoji.** The bot doesn't know which button to click.
**Solution 2:** Check your server's claim button emoji. In the Preset Editor's **Claim Emojis** section, use the *actual* emoji (e.g., `❤️` or `👍`), NOT the text name (like `:heart:`). If your server uses default buttons, uncheck the override box in the Editor to use defaults.

### ❓ The bot claims random cheap characters right before the reset!
**Cause:** You have the **Panic Claim** (`snipe_ignore_min_kakera_reset`) feature enabled. This feature forces the bot to claim *anything* in the last few minutes so you don't waste a claim right.
**Solution:** Turn off **Panic Claim** in your Preset Editor.

### ❓ The bot thinks every character has "0 ka" and acts weird
**Cause:** The bot cannot read kakera values because they are hidden on your server.
**Solution:** You must enable kakera values on your server by typing `$togglekakerarolls`.

### ❓ Error: `Slash /tu: FAIL - Could not fetch Mudae slash commands`
**Cause:** Discord rate-limits slash commands heavily, or your bot doesn't have permission to use slash commands in that channel.
**Solution:** 
1. Make sure you have permission to use `/wa` manually in that channel.
2. If you are using Slash Commands, your **Roll Speed** must be at least `2.0` seconds. Anything faster will get you rate-limited by Discord.

---

## 💎 Kakera & Power Management

### ❓ The bot is ignoring Kakera buttons!
**Cause:** Bad emoji configuration or conflicting settings.
**Solution:**
1. Did you accidentally enable **MK Kakera Only** (`mk_only`)? If yes, it will ignore all kakera except from `$mk` rolls.
2. In the Preset Editor, **uncheck** the Custom Kakera Emojis boxes unless your server uses custom emotes.
3. If your server uses `$toggleletters` (which changes Kakera names to things like `kakeraY2`), don't worry! The bot automatically ignores the "2" and clicks them anyway.

### ❓ The bot uses `$dk` when my power is still high!
**Cause:** In the late game, users can have over 100% max power (e.g., 320%). The bot defaults to 100% max power calculation, so it gets confused.
**Solution:** In the Preset Editor, find **Maximum DK Power** and set it to your actual max capacity (e.g., `320`).

---

## 👥 Multi-Account Sync & General Setup

### ❓ How do I run the bot on multiple accounts without them overlapping?
**Solution:** Use the Preset Editor to create a separate preset for each account. To prevent them from sending commands at the exact same time, use the **Wait Before Starting (start_delay)** setting.
*Example:* Set Account 1 start delay to `0`, Account 2 to `600` (10 minutes), and Account 3 to `1200`.

### ❓ The bot spams `$tu` every time my internet reconnects
**Solution:** This was fixed in recent updates. Make sure you are using the latest version of `mudae_bot.py`. The bot now remembers its timers even if the Discord gateway reconnects.

---

## 📱 How to run MudaRemote on Android (Termux)
*(Thanks to community member kr0o for this guide)*

You can run this bot 24/7 on your Android phone using Termux.
1. Download Termux from F-Droid.
2. Run this command to install dependencies:
   `pkg update && pkg upgrade -y && pkg install python python-tkinter git -y`
3. Clone the bot:
   `git clone https://github.com/misutesu-desu/MudaRemote.git`
   `cd MudaRemote`
4. Install libraries:
   `pip install discord.py-self inquirer requests`
5. *(Optional)* If you want to use the GUI Preset Editor on mobile, you need `Termux:X11`. Otherwise, just manually edit the `presets.json` file using a text editor.
6. Run the bot:
   `python mudae_bot.py --preset "YourPresetName"`
*(Don't forget to disable battery optimization for Termux so it runs in the background!)*
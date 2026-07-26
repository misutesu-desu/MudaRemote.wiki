# 🛠️ Troubleshooting & FAQ

> This guide applies to **MudaRemote v4.6.8** and covers the questions most frequently asked in the Discord support channels.

Before troubleshooting:

1. Save your preset.
2. Stop and restart the affected preset.
3. Make sure the same preset is not running twice.
4. Enable **Debug Mode** if the problem continues.
5. Never share your Discord token.

---

# 💻 Installation & Startup

## ❌ `pip is not recognized as an internal or external command`

Try running pip through Python:

```bash
python -m pip install -r requirements.txt
```

On Windows, use this if `python` does not work:

```bash
py -m pip install -r requirements.txt
```

If neither command works, reinstall Python and enable **Add Python to PATH** during installation.

Run the command from inside the extracted MudaRemote folder.

---

## ❌ I see `>>>` when entering commands

You opened the Python shell instead of Command Prompt.

Exit it:

```python
exit()
```

Then:

1. Open the MudaRemote folder in File Explorer.
2. Click the address bar.
3. Type `cmd`.
4. Press Enter.

Run MudaRemote commands in the black Command Prompt window, not after `>>>`.

---

## ❌ `BotBase.__init__() missing ... intents`

## ❌ `cannot import name 'commands' from discord.ext`

The official `discord.py` package conflicts with `discord.py-self`.

Run:

```bash
python -m pip uninstall -y discord.py discord.py-self
python -m pip install -r requirements.txt
```

Do not edit the source code to manually add Discord intents.

---

## ❌ The window opens and immediately closes

Check:

```text
logs.txt
```

For a source installation, start MudaRemote from a terminal so the error stays visible:

```bash
python mudae_preset_editor.py
```

Common causes include:

* Missing token
* Invalid preset
* Wrong working directory
* Missing dependencies
* Invalid `presets.json`
* Missing project files

---

## ❌ `Login failed` or `401 Unauthorized`

The token stored for that preset cannot authenticate.

1. Open the affected preset.
2. Enter a current token.
3. Click **Save Changes**.
4. Stop the old process.
5. Launch the preset again.

The token field may appear empty after reopening the Editor because MudaRemote stores tokens separately from `presets.json`.

Never post your token in Discord.

---

## ❌ `Unknown Channel`

The configured Channel ID is wrong or inaccessible.

Verify that:

* It is a text-channel ID.
* It is not a server, category or message ID.
* The account can view the channel.
* The account can send messages.
* The account can read message history.
* Mudae works in that channel.

If **Command Channel ID** is empty, commands such as `$tu` are sent in the Roll Channel.

---

# 🔄 `$tu` and Rolling

## ❌ The bot keeps sending `$tu`

First check the **Roll Type** field.

Correct:

```text
wa
ha
wg
hg
```

Incorrect:

```text
$wa
$ha
/wa
/ha
```

The Mudae prefix is configured separately.

Also make sure:

* The same preset is not running twice.
* Another MudaRemote process is not using the same account.
* Claim and Roll Intervals match the server.
* Slash commands work in the configured channel.

If `$tu` still repeats, enable Debug Mode and send the complete raw `$tu` response with the surrounding logs.

---

## ❓ Why does MudaRemote send `$tu` at startup?

This is normal.

MudaRemote uses `$tu` to learn:

* Claim availability
* Roll count and reset
* `$rt`
* Kakera power
* `$dk`
* Other enabled command states

A snipe-only preset normally performs this handshake and then enters **Ghost Mode**, where it waits silently.

---

## ❌ The bot has rolls but does not roll

Check:

* **Automatic Rolling** is enabled.
* Roll Type does not contain `$` or `/`.
* The bot is not paused.
* Inactive Hours are not active.
* Maintenance mode is not active.
* Smart Claim Timing is not intentionally waiting.
* `$tu` actually reports available rolls.
* The Roll Channel is accessible.

The following logs usually mean the bot is waiting normally:

```text
Humanized Waiting
Timing rolls to finish after reset
Rolls: 0
Snipe-only: Entering Ghost Mode
```

---

# 💖 Claiming & Wishlist

## ❌ The bot ignores a wishlist character

Check:

* The character is in the Wishlist.
* The preset was saved and restarted.
* The character is not in the Avoid List.
* A claim or `$rt` is available.
* A valid claim button is present.
* The claim emoji is allowed.
* Minimum Kakera and rank filters allow it.
* **Instant Self-Claim** is enabled for your own rolls.
* **Character Sniping** is enabled for other users' rolls.

Enable Debug Mode and look for:

```text
Wishlist: True
Action: Targeted for Claim
```

If the log says it targeted the character but no claim occurred, send the complete embed and logs.

---

## ❌ My Series Wishlist does nothing

Entering a series name is not enough.

You must also enable:

> **Series Sniping**

Series Sniping watches the configured channels and may target series characters rolled by other users as well.

---

## ❌ Every character is shown as `0 ka`

Kakera values are hidden on the server.

Enable them with:

```text
$togglekakerarolls
```

Without visible values, MudaRemote cannot correctly use:

* Minimum Kakera
* Value Sniping
* Highest-value selection
* Kakera-based Panic Claim rules

---

## ❌ `Claim Verification: Inconclusive`

This does not automatically mean the button was never clicked.

It means MudaRemote could not find enough evidence to confirm who received the character.

Check the actual Discord messages. If this happens repeatedly, send:

* The complete character embed
* The claim or cooldown message
* Debug logs from detection through verification
* The raw `$tu` response afterward
* Your Mudae language

Also state whether MudaRemote clicked the button, sent `$rt`, or ignored the message.

---

# 💎 Kakera

## ❌ The bot ignores Kakera buttons

The most common causes are:

### MK Kakera Only is enabled

When enabled, normal roll Kakera is ignored and only `$mk` rolls are considered.

Disable:

> **MK Kakera Only**

unless that is the behavior you want.

### The emoji list is incomplete

An enabled **Kakera Emojis** or **Chaos Emojis** override acts as a whitelist.

Any emoji missing from the list will be ignored.

Disable the override to restore the defaults, or add the exact internal emoji name.

### The power threshold is too high

Check **Kakera Power Thresholds**.

Example:

```text
kakeraY:80
```

means yellow Kakera is skipped below 80% power.

### Auto-Collect Kakera is disabled

**Auto-Collect Kakera** controls reactions on other users' rolls.

MudaRemote can still collect Kakera from its own automated rolls when this is disabled.

---

## ❌ The bot waits until all rolls finish before clicking Kakera

Enable:

> **Immediate Kakera Click**

When enabled, eligible Kakera is clicked while the batch is still rolling.

When disabled, MudaRemote waits until the batch finishes and sorts the available buttons using the Kakera Priority Order.

For very large roll batches, early buttons may expire before delayed processing begins.

**Immediate Kakera Click and Instant Self-Claim are different settings.**

---

## ❓ How do I collect Kakera only from my own rolls?

Disable:

> **Auto-Collect Kakera**

MudaRemote will stop collecting Kakera from other users' rolls but will continue handling eligible Kakera from its own automated rolls.

---

## ❌ Auto `$dk` does not activate even though power looks low

Make sure both are enabled:

* **Auto `$dk`**
* **Smart Power Refill**

Smart Power Refill does not use `$dk` merely because power looks low.

It waits until the current power is lower than the calculated cost of the next eligible Kakera reaction.

Also check:

* A `$dk` use is actually available.
* **Maximum DK Power** matches your account.
* `$tu` correctly reports power and reaction cost.

---

# 👥 Multiple Accounts

## ❓ How do I run MudaRemote on multiple accounts?

Create and save a separate preset for each account.

From the Editor, start each required preset.

From the command line:

```bash
python mudae_preset_editor.py --preset "Main" "Alt"
```

To run every saved preset:

```bash
python mudae_preset_editor.py --all
```

MudaRemote automatically adds a startup delay between active presets.

Do not open a separate MudaRemote instance for every account unless necessary. Presets running in one process can coordinate claim attempts more safely.

---

## ❓ Can I use the same account in multiple channels?

Create a separate preset for each channel.

Each preset should have its own:

* Roll Channel ID
* Command Channel ID when needed
* Wishes and filters
* Timing configuration

Be careful not to launch duplicate presets for the same channel.

---

# 📱 Termux

## ❌ How do I run MudaRemote on Android?

Install Termux from F-Droid, then run:

```bash
pkg update && pkg upgrade -y
pkg install python python-tkinter git -y
git clone https://github.com/misutesu-desu/MudaRemote.git
cd MudaRemote
python -m pip install -r requirements.txt
```

Run one preset:

```bash
python mudae_bot.py --preset "PresetName"
```

Run all presets:

```bash
python mudae_bot.py --all
```

Disable Android battery optimization for Termux if the process stops in the background.

The desktop `p` pause shortcut is not available in Termux. Use `Ctrl+C` to stop the process.

---

# 🐛 Before Reporting a Bug

Include all of the following in your first message:

```text
MudaRemote version: 4.6.8
Operating system:
Installation type: EXE / Source / Git / Termux
Preset name:
Mudae language:
Expected behavior:
Actual behavior:
Approximate time of the issue:
```

Attach:

1. The relevant section of `logs.txt`
2. Logs from before and after the problem
3. A complete screenshot of the Mudae message or embed
4. Raw `$tu` output when claims, rolls, timers or power are involved
5. Relevant preset settings with the token removed

Do not send only:

```text
It doesn't work.
```

The logs, complete embed and raw `$tu` response are usually required to identify what differs in your setup.

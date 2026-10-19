# 🚀 Setup

Everything you need before the first start: the app, your Discord token and the channel ID.

---

## 1. Get MudaRemote

**Windows:** download `MudaRemote.exe` from the [latest release](https://github.com/misutesu-desu/MudaRemote/releases/latest), put it in its own folder and double click it. You don't need Python for this.

**Mac, Linux or running from source:** you need Python 3.8 or newer.

```bash
git clone https://github.com/misutesu-desu/MudaRemote.git
cd MudaRemote
pip install -r requirements.txt
python mudae_preset_editor.py
```

If `pip` is not found, see [[Troubleshooting]].

---

## 2. Get your Discord token

> [!CAUTION]
> **Your token is your password.** Anyone who has it can fully access your Discord account. Never post it in Discord, in an issue or in a screenshot, and never send it to anyone, including the developer.

1. Open **Discord in your web browser**, not the desktop app, and log in.
2. Press **`F12`** to open Developer Tools.
3. Click the **Console** tab.
4. Paste this and press **Enter**:
   ```javascript
   window.webpackChunkdiscord_app.push([[Symbol()],{},req=>{for(const m of Object.values(req.c)){if(m.exports?.getToken)console.log(m.exports.getToken())}}]);
   ```
5. Copy the token it prints and paste it into the **Discord account token** field in Quick Setup.

If the console prints nothing, use the Network tab instead:

1. Open the **Network** tab in Developer Tools and click any channel in Discord.
2. Type `api` in the filter box and click one of the requests.
3. Under **Request Headers**, copy the value of **Authorization**. That is your token.

If you change your Discord password, you get a new token. Paste the new one into the preset and save.

MudaRemote does not keep the token in `presets.json`. Windows encrypts it with DPAPI, macOS and Linux use the system keyring, and Termux uses app-private storage. That is why the token field can look empty when you reopen the editor.

---

## 3. Get the channel ID

1. In Discord, open **User Settings → Advanced** and turn on **Developer Mode**.
2. Right click the channel where you roll and click **Copy Channel ID**.
3. Paste it into the **Roll channel ID** field in Quick Setup.

In the full editor you can also set a **Command Channel ID** if you want `$tu`, `$daily` and `$dk` to go to another channel.

---

## 4. Save and start

Quick Setup asks for the rest: which rolls to use, what to claim and which Kakera to collect. Check the summary and click **▶ Save & Start Bot**.

Every setting is explained in the [[Configuration Guide]].

### More than one account

Make one preset per account, each with its own token, and start them all. They can run at the same time.

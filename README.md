<div align="center">

<img src="assets/XiBanner.png" alt="xtc for Xianyu" width="620">

### xtc for iOS Xianyu

**Use 闲鱼 in English  •  Block All Login Prompts  •  Save Links**

![iOS](https://img.shields.io/badge/iOS-14%2B-000000?style=flat-square&logo=apple&logoColor=white)
![Xianyu](https://img.shields.io/badge/Xianyu-7.29.50-FFE60F?style=flat-square)
![Certificates](https://img.shields.io/badge/certs-free%20·%20paid%20·%20enterprise-2E77D0?style=flat-square)
![Jailbreak](https://img.shields.io/badge/jailbreak-not%20required-6E56CF?style=flat-square)

**[Features](#features)  •  [Installation](#installation)  •  [What it doesn't do](#what-xtc-does-not-do)  •  [FAQ](#faq)  •  [Support](#support)**

</div>

---

> [!NOTE]
> xtc ships as a single `.deb` you inject into your **own** Xianyu `.ipa`. No Xianyu binary is distributed here — you bring your own. Visit [our site](https://xyu.xtc.dev) for Feather, KSign, TrollStore and other open-in links including ipa downloads.

## Why?

Xianyu (闲鱼) is China's largest second-hand market - I simply wanted to look around and browse without buying but no matter how hard I tried, I could not create an account - so this tool was born. Additionally, the whole app is Chinese, Google Translating screenshots on every screen gets annoying, and searching means knowing what *"加绒裤子"* is. xtc translates the app **in place**: menus, badges, listing titles, descriptions, even your searches. Same app, same layout, just readable and useable.

<br>


<div align="center">
  <img src="assets/main.png" alt="Home, search and a listing, all in English" width="1140">
  <img src="assets/mainshare.png" alt="Home, search and a listing, all in English" width="1140">
</div>

<br>


## Features

<table>
<tr>
<td width="45%" valign="middle">

### 🏠 The whole app, in English
Tabs, filters, badges, categories, conditions, shipping tags, seller credit — 4,000+ hand-picked translations so the UI reads naturally, not machine-garbled.

</td>
<td width="50%" align="center">
<img src="assets/home.gif" alt="Home screen: original vs xtc" width="380">
</td>
</tr>

<tr>
<td width="50%" align="center">
<img src="assets/search.gif" alt="Search results: original vs xtc" width="380">
</td>
<td width="45%" valign="middle">

### 🔎 Search results you can actually read
Listing titles on the results grid are translated as you scroll, right in the card. Prices, condition, location and "X want" — all in English.

</td>
</tr>

<tr>
<td width="45%" valign="middle">

### 📄 Full listing descriptions
Open a listing and the title, description and spec table (brand, condition, size, season…) come through in English — seller credit and trade notices too.

</td>
<td width="50%" align="center">
<img src="assets/listing.gif" alt="Listing page: original vs xtc" width="380">
</td>
</tr>

<tr>
<td width="50%" align="center">
<img src="assets/searching.gif" alt="English to Chinese search button" width="380">
</td>
<td width="45%" valign="middle">

### ✍️ Search in English
Tap **English → 中文** above the keyboard, type *in English*, and xtc searches Xianyu in Chinese for you. Or drop it in the box to edit first.

</td>
</tr>

<tr>
<td width="45%" valign="middle">

### 🗂️ Share Sheet & Saved lists
Tap share on any listing → **Add to List**. Keep multiple lists, browse them with photos and prices, export them, and you can export or back them up to your keychain so they survive a reinstall. Share sheet also allows easy copying of share links. 

</td>
<td width="55%" align="center">
<img src="assets/lists.gif" alt="Share menu and saved list" width="380">
</td>
</tr>
</table>

### …and the rest

- **Pick your translator** — xtc server (free, no key), on-device (offline, private), or your own free or paid Gemini key (recommended). Separately for descriptions, grid titles and search.
- **No login prompts** — the login popup and the yellow "log in" bar stay out of your way while you browse, always.
- **Videos that keep playing** — listing videos work on every launch, not just the first.
- **Clean share links** — copy a web or mobile link to any listing in one tap.
- **xtc settings** — opened from the home screen logo, a floating gear, or wherever you like. Yellow, obviously.

<br>

## Installation

**Easy Installation**
1. Download the latest bundled ipa (xyu.xtc.dev)
2. Open ipa in **Sideloadly** (or any signer like Feather, KSign, Trollstore).
3. Sign and install using your own free developer certificate.
4. Open Xianyu, tap the **xtc** logo top-right to see the settings.

<br>

**Manual Installation**
1. Download the latest **`.deb`** from [Releases](../../releases).
2. Obtain a decrypted ipa of the target application (e.g. from Decrypt.day) 
3. Open your Xianyu `.ipa` in **Sideloadly** (or any signer that supports injecting tweaks).
4. Add the `.deb` as a tweak, sign with your certificate and install. (Substrate, Substitute not required) 
5. Open Xianyu, tap the **xtc** logo top-right to see the settings.

<br>

## What xtc does **not** do

> [!WARNING]
> Please read.

- ❌ **It is not a ban-evasion or anti-detection tool.** It doesn't spoof your device, fake identifiers or hide anything from Xianyu.
- ❌ **It does not ship or redistribute Xianyu on GitHub** You supply your own `.ipa` e.g. from Decrypt.day.
- ❌ **Translations aren't perfect.** Machine translation of casual long listings will occasionally be funny or incorrect. Always check sizes and prices against the original before you buy. Gemini currently remains the best method for natural translations.
  
- ❌ **Not everything is translated.. yet.** Many screens or pages in the app have different content and are often built differently, unable to be affected by our current translation dictionary, some are also static images despite looking like regular text labels. Over time as more labels are gathered and images are found they can be added. 

<br>

## FAQ

<details>
<summary><b>What leaves my phone?</b></summary>
<br>

xtc is upfront about its network use. Nothing here touches your Xianyu account, and nothing identifies your device.

| When | Goes to | What's sent |
|---|---|---|
| Translating with **xtc server** (default) | xtc translate server | The Chinese text being translated |
| **English search** with xtc server | xtc translate server | The English words you typed |
| Translating with **your own Gemini key** | Google (directly) | The text, with your key |
| Translating **on-device** | Nowhere | — |
| First Opening the App | xtc server | App version, xtc version, a random install ID |

The install ID is random bytes generated on your phone — it isn't derived from your device, UDID or account, and it changes when you update. It's there so announcements (like "update available") can be targeted to the right version. You can see it under **xtc settings → XTC Settings → About This Install**.

</details>

<details>
<summary><b>Do I need to log in?</b></summary>
<br>No — you can browse and search without an account. You'll need one to actually message sellers or buy, but most use an agent like Superbuy. This tool has *only* been tested without an account, bugs or issues may arise when logged in due to the lack of testing.
</details>

<details>
<summary><b>Which translation method should I pick?</b></summary>
<br><b>xtc server</b> is the default and the best balance. <b>On-device</b> works offline and sends nothing anywhere, but it's less accurate. <b>Own Gemini key</b> is great if you already have one and can be easily acquired for free at <a href="https://aistudio.google.com/api-keys">Google AI Studio</a>. If the xtc server stops working, my personal credits (paid) have likely been exhausted.
</details>

<details>
<summary><b>What languages are supported?</b></summary>
<br>Currently only English - This tool was mainly created for my own personal use but support for additional languages could be easily added. If you are willing to test and help the development into your own native language - feel free to message me. 
</details>

<details>
<summary><b>Can I turn off parts of it?</b></summary>
<br>Yes — almost everything has a switch in xtc settings: app text, grid titles, auto descriptions, the search button, the login popup, the share menu. 
</details>

<details>
<summary><b>Does it work on a jailbroken device?</b></summary>
<br>It's built for sideloading on non-jailbroken devices. It contains no jailbreak-detection bypass of any kind. It has been tested on a Rootless jailbreak without issues, but stability on a jailbroken environment has not been fully verified or whether the app has further protections for detecting jailbreaks. 
</details>

<br>

## Support

All xtc tools are, and will forever stay, free. If xtc saved you a few Google Lens/Translate screenshots, you can support development from **Settings → Support Development** inside the app, or join the [Telegram group](https://t.me/xtcdev) to chat, report bugs and get updates.

<br>

## Disclaimer

> xtc is an independent, educational project. It is **not affiliated with, endorsed by, or connected to Xianyu, Alibaba or Taobao** in any way. "闲鱼", "Xianyu" and related names and logos are trademarks of their respective owners. No Xianyu software is distributed in this repository — you must supply your own copy. Use at your own risk.

---
<br>

<div align="center">

Made with ♥︎

<img src="assets/xtc.png" alt="Team XTC" width="60">

</div>

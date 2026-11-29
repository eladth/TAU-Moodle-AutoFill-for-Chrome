# TAU Moodle AutoFill for Chrome

A lightweight Chrome extension (Manifest V3) designed to automate login prompts across Tel Aviv University (TAU) portals, including Moodle and university SSO login pages.

---

## ⚠️ Important Security & Privacy Notice

* **Unencrypted Local Storage:** Credentials (Student ID, username, and password) are saved directly in your browser's local storage (`chrome.storage.local`) in **plaintext (unencrypted)**. They are never sent to any external server or third-party service, but anyone with direct access to your local browser profile or dev tools can view them.
* **Do Not Use on Public Computers:** Do not use or store your credentials with this extension on shared computers (such as campus computer labs or library terminals).
* **Built with AI:** This project was developed and scaffolded with the assistance of Artificial Intelligence (AI). Review the source code before running it in your environment.

---

## Features

* **Student ID Autofill:** Automatically populates your 9-digit Israeli ID number (תעודת זהות).
* **Optional Credentials:** Supports storing an optional TAU username and password for zero-click authentication.
* **Auto-Submit:** Optional setting to automatically submit login forms upon detection.
* **Hebrew Form Detection:** Smart DOM matching configured specifically for TAU's Hebrew authentication layouts and dynamic form renders.
* **Context Menu Support:** Right-click anywhere on a TAU page and select **"Fill TAU Form"** to trigger manual autofill.

---

## Installation

Since this extension is not currently published on the Chrome Web Store, you can load it manually as an unpacked extension:

1. **Download or Clone the Repository:**
   ```bash
   git clone https://github.com/eladth/TAU-Moodle-AutoFill-for-Chrome.git
   ```
2. **Open the extensions page:** go to `chrome://extensions` (or `brave://extensions`, `edge://extensions`).
3. **Turn on Developer mode** (toggle in the top-right corner).
4. **Click "Load unpacked"** and select the `TAU-Moodle-AutoFiller` folder inside the repository (the one that contains `manifest.json`).
5. **Pin the extension** (optional): click the puzzle-piece icon in the toolbar and pin **TAU Moodle ID Autofiller**.

To update, pull the latest changes (or download again) and click the reload ↻ icon on the extension's card.

---

## Usage

1. Click the extension icon to open the popup.
2. Enter your **Student ID** (required) and, if you want, your **username** and **password**.
3. Tick **Auto-submit forms** if you want the login form submitted automatically.
4. Click **Save Settings**.
5. Open any TAU login page. The form is filled in automatically. If it isn't, right-click the page and choose **Fill TAU Form**.

To remove everything the extension stored, open the popup and click **Clear All Data**.

---

## Permissions

| Permission | Why |
| --- | --- |
| `storage` | Saves your ID and optional credentials locally |
| `activeTab` | Talks to the current TAU tab from the popup |
| `contextMenus` | Adds the **Fill TAU Form** right-click option |
| Access to `*.tau.ac.il` | Fills in login forms on TAU sites only |

---

## Project Structure

```
TAU-Moodle-AutoFiller/
  manifest.json   Extension manifest (Manifest V3)
  content.js      Detects TAU login forms and fills them in
  background.js   Right-click menu
  popup.html/js   Settings popup
  icon*.png       Icons
```

---

## License

[MIT](LICENSE). See the license for the full no-warranty terms.

## Disclaimer

This project was created with the help of AI. It is not affiliated with or endorsed by Tel Aviv University or Moodle. It is provided "as is", without warranty of any kind, express or implied. In no event shall the author be liable for any claim, damages or other liability arising from the use of this software, including locked accounts, leaked credentials or failed logins. Use it at your own risk.

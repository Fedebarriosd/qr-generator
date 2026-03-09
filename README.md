# QR Generator

A lightweight, offline-first QR code generator that runs directly in your browser. No server, no dependencies, no data stored.

Supports four modes:
- **URL** — generate a QR code from any web address
- **Text** — encode any plain text
- **Contact** — create a scannable vCard with name, phone, email, organization, and website
- **WhatsApp** — make a quick link to your WhatsApp chat

---

## How to use

Just open `qr-generator.html` in any modern browser. No installation required.

```bash
xdg-open qr-generator.html
```

Fill in the form, and the QR code generates instantly. You can download it as a PNG or copy the raw data.

> The first time you open it, the app fetches the [QRious](https://github.com/neocotic/qrious) library from a CDN. After that it works fully offline.

---

## Desktop shortcut (Linux)

To add it as an application entry on your system:

**1. Move the files to your local apps folder:**
```bash
mkdir -p ~/.local/share/apps/qr-generator
mv qr-generator.html LICENSE ~/.local/share/apps/qr-generator/
```

**2. Create the `.desktop` file:**
```bash
nano ~/.local/share/applications/qr-generator.desktop
```

Paste the following (replace `YOUR_USER` with your actual username):
```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=QR Generator
Comment=Offline QR code generator
Exec=xdg-open /home/YOUR_USER/.local/share/apps/qr-generator/qr-generator.html
Icon=emblem-symbolic-link
Terminal=false
Categories=Utility;
```

**3. Apply permissions and refresh:**
```bash
chmod +x ~/.local/share/applications/qr-generator.desktop
update-desktop-database ~/.local/share/applications/
```

---

## License

This project is licensed under the [GNU Affero General Public License v3.0](LICENSE).  
Copyright (C) 2026 [FedeB](https://www.fedebarriosd.com)

# ![Logo](https://github.com/Andiweli/AmiMAIL/blob/main/images/mail-icon.png) AmiMAIL Free

**A free native Mail client for AmigaOS 3.2+ — built with ReAction, IMAP, SMTP and AmiSSL.**

![Version](https://img.shields.io/badge/version-2.4.0-blue)
![AmigaOS](https://img.shields.io/badge/AmigaOS-3.2%2B-orange)
![Mail](https://img.shields.io/badge/IMAP%20%2F%20SMTP-red)
![ReAction](https://img.shields.io/badge/GUI-ReAction-green)
![AmiSSL](https://img.shields.io/badge/TLS-AmiSSL-lightgrey)
![AI](https://img.shields.io/badge/AI-assisted%20coding-6e7781)

[![Join The Lair on Discord](https://img.shields.io/badge/Discord-The%20Lair-5865F2?logo=discord&logoColor=white)](https://discord.gg/AB3WVBqD5G)
[![Support via PayPal](https://img.shields.io/badge/Support%20via-PayPal-0070BA?logo=paypal&logoColor=white)](https://paypal.me/andiweli)

<a href="https://andiweli.itch.io/amimail">
  <img src="https://raw.githubusercontent.com/Andiweli/andiweli.github.io/21e22c47e78104160a9810a07dec1cefe845c3d6/images/badge-color.svg"
       alt="Get AmiMAIL on itch.io" width="160">
</a>

> [!IMPORTANT]
> The program will continue to be free available on [Aminet](https://aminet.net/package/comm/mail/AmiMAIL) and [GitHub](https://github.com/Andiweli/AmiMAIL) with service and performance updates but without further features. However, if you would like to support my work and future development, you can purchase the [paid version 3.x on itch.io](https://andiweli.itch.io/amimail) where you will receive new features and design optimisations. 
> Thank you so much for your support!

> [!NOTE]
> **AmiMAIL is now also available as a boxed version!** For those who like to hold something physical in their hands, AmiMAIL can now be purchased from the [APC-TCP Amiga online shop](https://www.amigashop.org/product_info.php?products_id=521) for €19.

## 🌐 About

AmiMAIL Free is a lightweight native **Email client for AmigaOS 3.2+**, 3.3 Beta, 3.9/Coffin and 4.1. It provides a classic ReAction interface while connecting directly to any **IMAP and SMTP over AmiSSL/TLS**. Messages remain on the server and are accessed live through IMAP. AmiMAIL does **not** maintain a local offline mail database.

![AmiMAIL App screen](https://github.com/Andiweli/AmiMAIL/blob/main/images/amimail1.jpg)
![AmiMAIL App screen with configuration requester](https://github.com/Andiweli/AmiMAIL/blob/main/images/amimail2.jpg)

## 📧 Features

A native AmigaOS 3.2+ mail client with a ReAction interface.

### Accounts and connections

- Manage multiple **IMAP/SMTP accounts** with individual server settings, credentials and signatures.
- Add, remove, reorder and enable or disable accounts.
- Connect using **SSL/TLS or STARTTLS** through AmiSSL.
- Configure independent startup and periodic Inbox checks for each account.
- Log in automatically using locally encrypted account credentials.

### Messages and folders

- Compose messages, **Reply, Reply All and Forward**.
- Create, save, reopen, edit and send **IMAP drafts**.
- Detect standard system folders automatically or assign them manually.
- Browse nested folders in an expandable tree with remembered state.
- Move and delete messages, including multiple selected messages.
- Empty Trash and Spam/Junk folders; mark messages as read/unread or flagged/unflagged.
- Sort messages by **date** and display their reply status.
- Read plain-text messages and text converted from HTML mail, with MIME and character-encoding support.

### Attachments and contacts

- Send attachments and preserve them when forwarding messages.
- Save selected attachments and embedded images from received mail.
- Remember the last attachment save directory.
- Manage a local **Contacts / Address Book**.
- Import **CSV and VCF/vCard** files with duplicate detection.
- Select contacts for **To, CC and BCC**.

### Notifications and interface

- Configure per-account notification sounds and optional **Herald notifications** with new-mail counts and subjects.
- Keep checking for mail while AmiMAIL is iconified.
- View transfer progress and cancel supported operations.
- Restore window positions, sizes and the message-list/preview layout.
- Use keyboard shortcuts, mouse-wheel scrolling and native message selection.

### Desktop integration

- Open clickable web links and email addresses from the mail preview.
- Handle **mailto:** links through the existing AmiMAIL instance.
- Check for updates and download releases from GitHub to **RAM:**.
- Expose mail status through the **AmiMAILStatus** environment variable.
- Use the **English or German interface**, with documentation in both languages.

### Mail storage

- Access messages directly through IMAP without a permanent offline mailbox database.
- Process temporary mail and attachments on disk, retaining recovery copies after failed or uncertain transfers.

## AmiMAIL Paid (Pro) vs. AmiMAIL Free

| Feature | Pro | Free |
|---|:---:|:---:|
| **The basics** | | |
| Multiple IMAP/SMTP accounts, SSL/TLS & STARTTLS (AmiSSL) | ✔ | ✔ |
| Drafts, nested folders, attachments, address book | ✔ | ✔ |
| Herald notifications, English & German interface | ✔ | ✔ |
| **Systems** | | |
| AmigaOS 3.2 / 3.3 | ✔ | ✔ |
| AmigaOS 3.9 (with or without BoingBags) & AmigaOS 4.1 – one executable | ✔ | ✔ |
| Mouse wheel | ✔ | ✔ |
| ReAction version check – clear message instead of a crash | ✔ | ✔ |
| **HTML view (new in 3.4)** | | |
| HTML mails with layout: tables, colors, fonts, links | ✔ | ✘ |
| Embedded images (GIF, PNG, JPEG, BMP) | ✔ | ✘ |
| Privacy-friendly remote images: no cookies, no referer, no tracking pixels | ✔ | ✘ |
| Safe HTML: scripts and forms are removed | ✔ | ✘ |
| Show selected senders as plain text | ✔ | ✘ |
| **Message list & preview** | | |
| Conversation view `[+]`/`[-]` | ✔ | ✘ |
| Search by subject & sender (Right-Amiga+F) | ✔ | ✘ |
| Selectable, saved columns & attachment column | ✔ | ✘ |
| Header area (From, To, Cc, Date, Subject), can be hidden | ✔ | ✘ |
| MultiView-style keyboard scrolling | ✔ | ✘ |
| Faster sorting, scroll position kept after delete/move | ✔ | ✘ |
| **Accounts & compose** | | |
| Unread count in account tab, e.g. "Work (3)" | ✔ | colored tab only |
| Apply settings to all accounts, folder state per account | ✔ | ✘ |
| Address book autocomplete in To, Cc and Bcc | ✔ | ✘ |
| Multiple attachments at once & drag & drop from Workbench | ✔ | ✘ |
| "Add sender to contacts" & improved vCard/CSV import | ✔ | ✘ |
| **Security & reliability** | | |
| Clear TLS & certificate messages (self-signed, expired, wrong host) | ✔ | ✘ |
| Credentials never left in freed memory | ✔ | ✘ |
| **Updates & extras** | | |
| Future new features | ✔ | ✘ |
| Future service updates | ✔ | ✔ |
| Price | from 7.99 € | Free (this repo & Aminet) |

**[Get AmiMAIL Pro on itch.io](https://andiweli.itch.io/amimail)** for HTML mail, conversation-view, subject-search, mail-header and much more as well as support and ongoing development – or start with AmiMAIL Free and upgrade later.

## 🔐 Account Security

### Stored credentials

AmiMAIL encrypts stored account credentials using **AES-256-GCM**.
A local encryption key is stored alongside the account configuration
in `ENVARC:AmiMail`, allowing automatic login without a startup
master-password prompt.

Anyone who can read both the configuration and its matching key can
decrypt the credentials. This includes access through disk images
or backups. Treat the account directory and its backups as sensitive
data.

### Temporary mail files

AmiMAIL does not maintain a permanent offline mailbox database.
Temporary messages, drafts and attachments can nevertheless be
stored **unencrypted** in `PROGDIR:Spool` or the configured spool
directory.

Recovery copies may remain after interrupted, failed or uncertain
transfers to prevent data loss. Inspect these files before deleting
them, and remove unneeded copies only while AmiMAIL is not running.

## 🌐 Installation

1. Download the latest AmiMAIL release and extract it to an Amiga drawer.
2. Install **AmiSSL 5.x** and make sure the `AmiSSL:` assign and CA certificates are available.
3. Make sure the Amiga has a working TCP/IP connection and the correct system date and time.
4. Start `AmiMAIL`.
5. Open the account settings and configure your server.
6. Save the account settings; AmiMAIL creates its local encryption key automatically.

## ⚙️ Requirements

- **AmigaOS 3.2+**, 3.3 Beta, 3.9/Coffin or 4.1
- 68020 CPU or newer
- ReAction
- TCP/IP stack with `bsdsocket.library` V4
- **AmiSSL 5.x** with a valid `AmiSSL:` assign and current CA certificates
- Correct system date and time for TLS certificate validation

AmiMAIL has been tested on accelerated Amiga systems including **PiStorm32 / CM4**, from HiRes Interlace configurations up to higher-resolution P96 screens.

## 🌍 Languages

AmiMAIL supports:

- **German** when AmigaOS is configured for German
- **English** on all other system language configurations

Additional interface languages are not planned.

## ⚠️ Limitations

- No local/offline mail cache
- No local full-text search database
- Plain-text message composition rather than an HTML editor
- German and English user interface only

## 🔗 References

- [AmiSSL project](https://github.com/jens-maus/amissl)

## ❤️ Support

If you enjoy this project and would like to support my work, you can make a small contribution via PayPal.

Your support helps me spend more time maintaining existing projects, fixing bugs, improving compatibility, and working on new features.

[![Support via PayPal](https://img.shields.io/badge/Support%20via-PayPal-0070BA?logo=paypal&logoColor=white)](https://paypal.me/andiweli)

[![Join The Lair on Discord](https://img.shields.io/badge/Discord-The%20Lair-5865F2?logo=discord&logoColor=white)](https://discord.gg/AB3WVBqD5G)

Thank you for your support!

## 📧 Legal

Copyright © 2026 Andreas 'Andiweli' Stürmer. All rights reserved.

The source code of AmiMAIL is not published. The program may only be used and redistributed as permitted by the license that comes with it. Earlier releases remain subject to the license they were originally distributed with.

**Amiga** and **AmigaOS** are trademarks of their respective owners. AmiSSL and other third-party components remain subject to their own licenses.

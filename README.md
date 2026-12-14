# Privacy Policy for ServerGlance

**Last Updated:** December 15, 2026

**ServerGlance** ("we," "our," or "us"), developed by **FKT Yazılım**, is committed to protecting your privacy. This Privacy Policy explains how your information is handled when you use our mobile application for **iPhone (iOS)** and **Android**. Where the two differ, this policy says so.

## 1. Our Core Principle: "Local-First" & Zero-Knowledge
We operate on a strict **Local-First** architecture.
* **No Backend Servers:** We do not own or operate a central server to store your data.
* **No Account Required:** You never need an account to use the app. Signing in is optional and only used to keep your purchases across devices (see 4C).
* **Direct Connection:** When you connect to a server, the connection is established directly between your mobile device and your server via an encrypted SSH tunnel. We (FKT Yazılım) never see, store, or intercept your data.

## 2. Data We Do NOT Collect
We explicitly do **NOT** collect, store, or transmit:
* Your SSH Private Keys, Passwords, or sudo passwords.
* Your Server IP addresses or Hostnames.
* Your Terminal command history or logs.
* The results of security scans of your servers.
* Your AI provider keys or the questions you ask the AI assistant.
* Your personal contact information (Name, Email, Phone Number), unless you choose to sign in (see 4C).

All sensitive data (passwords, sudo passwords, private keys, AI keys and security scan results) is stored exclusively in your device's secure storage (**Apple Keychain** on iOS / **Android Keystore** on Android) using industry-standard encryption.

## 3. Security Scan
The optional **Security Scan** checks the configuration of a server you choose:
* It runs a **read-only** script on your server over your own SSH connection. It never changes anything on the server.
* If some checks need administrator rights, the app may ask for your **sudo password**. It is sent only to your server over SSH and is saved only in your device's secure storage (Keychain / Keystore).
* The scan results (grade, findings, and the facts they are based on) are stored **only on your device**, encrypted, so you can see your last grade.

### Vulnerability lookup (OSV.dev)
To tell you which known security vulnerabilities your pending updates fix, and how many other known issues have no fix yet, the app sends requests **directly from your device** to **OSV.dev**, a free, public vulnerability database run by Google's open-source security team. These requests contain only:
* the operating system name and version (for example "Ubuntu 24.04"),
* on Debian and Ubuntu, the names and version numbers of the installed software packages (for example "openssl 3.0.2-0ubuntu1.15").

Vulnerability details fetched from OSV.dev are kept on your phone for up to a week so a new scan does not ask again.

It does **not** contain your server's IP address, hostname, username, credentials, or any other scan result. As with any internet request, OSV.dev can see your device's IP address. We do not receive or store any of this data.
* *OSV.dev:* [https://osv.dev](https://osv.dev) · *Google Privacy Policy:* [https://policies.google.com/privacy](https://policies.google.com/privacy)

On Rocky Linux / AlmaLinux / RHEL servers, the vulnerability ratings come from your server's own package manager; OSV.dev is only asked for the advisory titles (advisory identifiers only).

## 3a. ServerGlance Guard (optional subscription)
If you turn on Guard for a server, the app installs a small script on **your** server. Every 5 minutes it compares SSH keys, users, sudo rights, the SSH configuration, password changes, open ports, scheduled tasks and services with the previous check. It also notices failing services and scheduled jobs and TLS certificates close to expiry (read from files on the server; nothing is fetched), and domain registrations close to expiry (see below), and once a week sends a summary with counts only.

Alerts go **directly from your server** to the services you choose, using your own accounts. They never pass through us, and we never see them:

* **Telegram:** your own bot. The message contains the server name you chose and what changed. *Telegram Privacy Policy:* [https://telegram.org/privacy](https://telegram.org/privacy)
* **Email:** sent through your own mail account (SMTP). Your mail provider, for example Google or Apple if you use Gmail or iCloud, handles the message under its own privacy policy.
* **ntfy (optional):** a short note with no server details ("one of your servers has a new message") and a link that opens the server in the app. Anyone who knows the topic name can read an ntfy.sh topic, which is why the note carries no details. *ntfy Privacy Policy:* [https://ntfy.sh/docs/privacy/](https://ntfy.sh/docs/privacy/)
* **Healthchecks.io (optional):** your server sends a plain "still running" signal, with no server details. *Healthchecks.io Privacy Policy:* [https://healthchecks.io/privacy/](https://healthchecks.io/privacy/)

**Pending security updates:** once a day Guard reads, from your server's own package manager data, which security updates are waiting to be installed, and alerts you about one that has waited for more than a day. Nothing is fetched from the internet for this.

**Domain expiry check:** once a day your server asks the public RDAP service **rdap.org**, which forwards to each domain's registry, when the domains in its TLS certificates expire. Only the domain names are sent (domain registrations are public information); like any internet request, the service sees your server's IP address. You can turn this off by adding `DOMAIN_CHECK=off` to Guard's settings on the server.

Your bot token, mail password, ntfy token and other Guard settings are stored only on your server, readable by root, and are not kept on your phone. Removing Guard deletes them and everything Guard stored on the server.

To notice if someone switched Guard off or changed it, the app keeps its own copy of the last check (user names, SSH key fingerprints, open ports and similar facts about your server) and a checksum of the alert settings (not the settings themselves) in your phone's encrypted storage (Keychain / Keystore). It never leaves your phone and is deleted when you remove Guard or the server from the app.

## 3b. Checks from this phone (Guard, optional)
Instead of (or as well as) the Guard script, you can let **this phone** check a server. You turn it on per server; it is off by default.

* **Background checks:** on iPhone, when iOS allows it (often a few times a day); on Android, about every 30 minutes while there is a network connection (Android may delay this to save battery); and each time you open the app. The phone connects to your server over your own SSH connection, runs the same read-only check script as the security scan, and compares the result with the state you last accepted. If something changed it shows a notification on this phone. The notification shows the server name you chose (or, for a new certificate, the domain) and how many changes there are; the details stay in the app.
* So that this works while the phone is locked, the login details of the servers you turn this on for stay readable after the phone's first unlock: on iPhone they are moved to the Keychain's "available after first unlock" setting instead of "only while unlocked" (turning the checks off, or removing the server, switches them back); on Android the Keystore-encrypted storage works this way already. They never leave the device.
* In the background the phone only connects to a server whose identity (SSH host key) it already knows; if the identity changes it does not connect and tells you.
* **New vulnerabilities:** once a day the phone asks **OSV.dev** again about the packages from your last scan, exactly as described in section 3 (package names and versions only). For a newly listed issue it also fetches OSV.dev's public record by its identifier (nothing else is sent), to tell you only about issues that have a fix or a high rating.
* **Ports from outside:** if you tap TRY_PORTS, the phone tries to open a connection to the open ports of your server's own address. No data is sent.
* **Domains you own:** the phone checks a domain only after you prove it is yours, either by letting the app put a short random file on your web server over SSH (read back over the web, then deleted) or by adding a DNS record. For a verified domain the phone:
  * asks **Cert Spotter** (SSLMate), a public Certificate Transparency search service, which certificates were issued for the domain. Only the domain name is sent. *SSLMate Privacy Policy:* [https://sslmate.com/legal/privacy](https://sslmate.com/legal/privacy)
  * looks up DNS records of the domain and its subdomains through **Cloudflare DNS** (`cloudflare-dns.com`). Only the names are sent. *Cloudflare 1.1.1.1 Privacy:* [https://developers.cloudflare.com/1.1.1.1/privacy/public-dns-resolver/](https://developers.cloudflare.com/1.1.1.1/privacy/public-dns-resolver/)
  * requests `/.git/HEAD` and `/.env` from the domain to see if they are public, reading only the first bytes.
* **End of support:** the phone asks **endoflife.date** when the PHP, Node.js and Python versions found on your server stop getting updates. Only the language name is sent (for example "php"); the answer is kept on the phone for a week. *endoflife.date:* [https://endoflife.date](https://endoflife.date)

As with any internet request, these services can see your phone's IP address. Results of these checks are stored only in your phone's encrypted storage. The last state you accepted and the known vulnerabilities are deleted when you turn the background checks off; verified domains and their certificate state stay until you remove the domain or the server.

## 3c. AI assistant (Guard, optional)
The AI assistant can explain a security-scan finding, suggest what to fix first, or say whether an open port or an alert looks dangerous. It is **off by default** and does nothing until you choose a provider and agree to its terms in the app.

* **Your own key, your own provider:** you choose the provider and enter your own API key: Anthropic (Claude), OpenAI, Google Gemini, Mistral AI, DeepSeek, xAI (Grok), OpenRouter, or your own OpenAI-compatible endpoint (for example Ollama or LM Studio on your network). Requests go **directly from your phone** to that provider; they never pass through us. The provider's own privacy terms and data-retention rules apply, and the app links to them before you agree. You pay the provider yourself.
* **On-device model (iPhone only):** on supported iPhones you can instead use Apple's on-device model. The question and the answer then stay on the phone.
* **What is sent:** only when you tap a question, and only the text the app shows you first: a security-scan finding, one firewall port with its rules, or one alert, plus the app's fixed instructions. Names, addresses, keys and passwords are replaced with placeholders before sending and turned back only on your phone. This masking is best effort and may miss something, which is why you see the exact text before it is sent.
* **What is stored:** your API key is kept only in your device's secure storage (Keychain / Keystore) and is never synced or backed up by the app. Turning the AI off stops all requests; the key stays on the phone until you delete it with DELETE_KEY (or PURGE_ALL_DATA). Answers are kept in the app's memory for 30 minutes so the same question is not paid for twice, and are not saved.
* **Answers are untrusted text:** they can be wrong. The app never runs a command from an answer; commands are only shown, and only when they pass the app's read-only checks. To avoid surprise costs the app stops after 200 AI requests a day.

## 4. Data We May Process (Third-Party Services)

While the core application functionality is offline and private, we use limited third-party services solely for functionality purposes:

### A. Payments & In-App Purchases (RevenueCat)
To manage the "Pro Version" unlock (Lifetime License) and the Guard subscription, we use **RevenueCat**.
* When you make a purchase, Apple (App Store) or Google (Google Play) processes the transaction.
* RevenueCat receives an anonymous User ID (or, if you signed in, your account identifier, see 4C) to validate your purchase receipt.
* If you use background checks (Guard), the app asks RevenueCat with the same ID, after your paid period ends, whether your subscription was renewed, so the checks stop when it was not. Nothing else is sent.
* We do not have access to your credit card information or billing address.
* *RevenueCat Privacy Policy:* [https://www.revenuecat.com/privacy](https://www.revenuecat.com/privacy)

### B. App Store Analytics (Apple/Google)
ServerGlance contains **no analytics or tracking SDK** and sends no usage data anywhere.
We may view aggregated, anonymous telemetry provided by the Apple App Store or Google Play Console (e.g., "The app crashed on 5 devices yesterday"). This data does not identify you personally and is used solely to fix bugs.

### C. Optional sign-in (Firebase Authentication)
Signing in is **optional**. Its only purpose is to link your purchases to an account so they also work on your other devices. Everything else in the app works without it.
* On iPhone you can sign in with **Apple** or **Google**; on Android with **Google**.
* Sign-in is handled by **Firebase Authentication** (Google). When you sign in, Firebase stores an account identifier and the email address Apple or Google shares with it. If you choose "Hide My Email" with Apple, only Apple's relay address is shared.
* The same account identifier is sent to **RevenueCat** as your User ID, so your Pro and Guard purchases follow your account.
* Your server list, IP addresses, credentials, scan results, AI keys and Guard settings are **never uploaded or synced**. They stay on your device (and Guard's settings on your server).
* **Signing out** returns the app to an anonymous purchase ID on this device.
* **Deleting your account:** Config → Account → Delete account. You confirm by signing in once more; the Firebase account is deleted, and for Apple the sign-in authorization is revoked. Your purchases stay with your App Store or Google Play account and come back with "Restore Purchases".
* *Firebase Privacy and Security:* [https://firebase.google.com/support/privacy](https://firebase.google.com/support/privacy)

### D. Font download (Google Fonts)
The app's font (JetBrains Mono) is downloaded once from **Google Fonts** and then kept on the phone. Only the font file is requested; as with any internet request, Google can see your device's IP address. *Google Privacy Policy:* [https://policies.google.com/privacy](https://policies.google.com/privacy)

## 5. Device Permissions
The app requests the following permissions for specific functions:
* **Network/Internet:** Required to establish SSH connections to *your* defined servers, for the security scan to query OSV.dev, for the optional checks from this phone (section 3b) and for the optional AI assistant (section 3c).
* **Notifications:** asked only when you turn on checks from this phone; used only for those local notifications.
* **Background work:** on iPhone, Background App Refresh lets iOS run the checks from this phone; you can turn it off in iOS Settings. On Android the checks are scheduled with the system's background work service and need a network connection; battery savers on some phones can stop them.
* **Biometrics (Face ID / Touch ID on iPhone, fingerprint or face unlock on Android):** Used locally to lock/unlock the application. Biometric data is processed by the operating system and is never accessible to the app.
* **Home Screen widget:** shows your server names and their last CPU, RAM and disk values. This data is shared only with the widget on the same device.
* **Haptic Feedback:** Used to provide tactile response during user interactions.

## 6. Security
We prioritize the security of your data:
* **Encryption at Rest:** All sensitive data stored on the device is encrypted via the `flutter_secure_storage` library, leveraging the device's native security infrastructure (Keychain on iOS, Keystore on Android).
* **Encryption in Transit:** All server communications occur via standard SSH (Secure Shell) protocols; requests to OSV.dev, Cert Spotter, Cloudflare DNS, endoflife.date and the AI providers use HTTPS (a self-hosted AI endpoint may use plain HTTP only on a local network address, which the app warns about).

## 7. Data Retention / Deletion
Since we do not store your data on our servers, there is nothing for us to delete, except the optional sign-in account (see 4C), which you can delete in the app at any time.
* **To delete your data:** Simply delete the ServerGlance application from your device. This will instantly wipe all locally stored server configurations and keys from the device's secure storage.
* You can also use the **"PURGE_ALL_DATA"** button within the app settings to clear data without uninstalling.
* Deleting a server in the app also deletes its credentials, its saved sudo password and its saved scan results.

## 8. Children's Privacy
ServerGlance is intended for developers and system administrators and is not directed at children under 13. We do not knowingly collect any information from anyone, including children.

## 9. Changes to This Policy
We may update our Privacy Policy from time to time. We will notify you of any changes by posting the new Privacy Policy on this page.

## 10. Contact Us
If you have any questions or suggestions about our Privacy Policy, do not hesitate to contact us at:

**FKT Yazılım**
* **Developer:** Fatih Kurt
* **Email:** info@fktyazilim.com
* **Website:** [https://fktyazilim.com](https://fktyazilim.com)

# Privacy Policy for ServerGlance

**Last Updated:** February 2, 2026

**ServerGlance** ("we," "our," or "us"), developed by **FKT Yazılım**, is committed to protecting your privacy. This Privacy Policy explains how your information is handled when you use our mobile application.

## 1. Our Core Principle: "Local-First" & Zero-Knowledge
We operate on a strict **Local-First** architecture.
* **No Backend Servers:** We do not own or operate a central server to store your data.
* **No Account Required:** You do not create an account with us to use the app.
* **Direct Connection:** When you connect to a server, the connection is established directly between your mobile device and your server via an encrypted SSH tunnel. We (FKT Yazılım) never see, store, or intercept your data.

## 2. Data We Do NOT Collect
We explicitly do **NOT** collect, store, or transmit:
* Your SSH Private Keys or Passwords.
* Your Server IP addresses or Hostnames.
* Your Terminal command history or logs.
* Your personal contact information (Name, Email, Phone Number).

All sensitive credentials (passwords and private keys) are stored exclusively on your device's secure hardware enclave (**Apple Keychain** for iOS / **Encrypted Keystore** for Android) using industry-standard encryption.

## 3. Data We May Process (Third-Party Services)

While the core application functionality is offline and private, we use limited third-party services solely for functionality purposes:

### A. Payments & In-App Purchases (RevenueCat)
To manage the "Pro Version" unlock (Lifetime License), we use **RevenueCat**.
* When you make a purchase, Apple/Google processes the transaction.
* RevenueCat receives an anonymous User ID to validate your purchase receipt.
* We do not have access to your credit card information or billing address.
* *RevenueCat Privacy Policy:* [https://www.revenuecat.com/privacy](https://www.revenuecat.com/privacy)

### B. App Store Analytics (Apple/Google)
We may view aggregated, anonymous telemetry provided by the Apple App Store or Google Play Console (e.g., "The app crashed on iPhone 15 devices 5 times yesterday"). This data does not identify you personally and is used solely to fix bugs.

## 4. Device Permissions
The app requests the following permissions for specific functions:
* **Network/Internet:** Required strictly to establish SSH connections to *your* defined servers.
* **Biometrics (FaceID / TouchID):** Used locally to lock/unlock the application. Biometric data is processed by the OS and is never accessible to the app.
* **Haptic Feedback:** Used to provide tactile response during user interactions.

## 5. Security
We prioritize the security of your data:
* **Encryption at Rest:** All sensitive data stored on the device is encrypted via the `flutter_secure_storage` library, leveraging the device's native security infrastructure.
* **Encryption in Transit:** All server communications occur via standard SSH (Secure Shell) protocols.

## 6. Data Retention / Deletion
Since we do not store your data on our servers, there is nothing for us to delete.
* **To delete your data:** Simply delete the ServerGlance application from your device. This will instantly wipe all locally stored server configurations and keys from the device's secure storage.
* You can also use the **"PURGE_ALL_DATA"** button within the app settings to clear data without uninstalling.

## 7. Changes to This Policy
We may update our Privacy Policy from time to time. We will notify you of any changes by posting the new Privacy Policy on this page.

## 8. Contact Us
If you have any questions or suggestions about our Privacy Policy, do not hesitate to contact us at:

**FKT Yazılım**
* **Developer:** Fatih Kurt
* **Email:** info@fktyazilim.com
* **Website:** [https://fktyazilim.com](https://fktyazilim.com)

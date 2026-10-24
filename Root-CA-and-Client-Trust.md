# Root CA and Client Trust Guide

To ensure that your internal servers, containers, and appliances display trusted green lock icons in modern web browsers without certificate warning screens, you must install and trust your **HomeLab Root Certificate** on your client devices.

You only need to do this **once per client device**. After the Root CA is trusted, all current and future certificates issued by your HomeLab Cert Manager will automatically be accepted as valid.

---

## 1. Creating the Root CA

1. Log in to HomeLab Cert Manager (`https://<IP>:8443`).
2. On the main dashboard, locate the **Root Certificate** card.
3. Click **Create Root Certificate**.
4. The system generates a cryptographically strong **4096-bit RSA** Root CA certificate with a 10-year validity period.
5. Click **Download Certificate** to save `HomeLab_Root_CA.pem` (or `rootCA.crt`).

---

## 2. Importing the Root CA into Client Operating Systems

### Windows 10 & 11

1. Double-click the downloaded `HomeLab_Root_CA.pem` file (or right-click and select **Install Certificate...**).
2. Choose **Local Machine** as the Store Location and click **Next** (requires Administrator rights).
3. Select **Place all certificates in the following store**.
4. Click **Browse...** and choose **Trusted Root Certification Authorities**.
5. Click **Next**, then **Finish**.
6. Restart your web browser (Chrome, Edge, Brave, etc.).

Alternatively, via PowerShell (Administrator):
```powershell
Import-Certificate -FilePath "C:\Path\To\HomeLab_Root_CA.pem" -CertStoreLocation Cert:\LocalMachine\Root
```

---

### Linux (Ubuntu, Debian, Proxmox VE, Raspberry Pi OS)

1. Copy the Root CA certificate to the system trust directory:
   ```bash
   sudo cp HomeLab_Root_CA.pem /usr/local/share/ca-certificates/homelab-root-ca.crt
   ```
2. Update the system CA certificates:
   ```bash
   sudo update-ca-certificates
   ```
3. Test using `curl`:
   ```bash
   curl -I https://certs.homelab.local:8443
   ```

---

### Linux (RHEL, Fedora, Rocky, AlmaLinux)

1. Copy the Root CA to the anchors directory:
   ```bash
   sudo cp HomeLab_Root_CA.pem /etc/pki/ca-trust/source/anchors/homelab-root-ca.crt
   ```
2. Update the trust store:
   ```bash
   sudo update-ca-trust extract
   ```

---

### macOS

1. Open **Keychain Access** (via Spotlight or Applications > Utilities).
2. In the left sidebar, select the **System** keychain.
3. Drag and drop `HomeLab_Root_CA.pem` into the certificate list.
4. Double-click the newly imported **HomeLab Root Certificate**.
5. Expand the **Trust** section.
6. Set **When using this certificate** to **Always Trust**.
7. Close the window and authenticate with your Mac user password or Touch ID.

---

### iOS & iPadOS

1. Send `HomeLab_Root_CA.pem` to your Apple device (via AirDrop, email, or a local web server).
2. Tap the file and accept **Profile Downloaded**.
3. Open **Settings** > **Profile Downloaded** (or **General** > **VPN & Device Management**).
4. Tap **Install** and enter your device passcode.
5. **Critical Step:** Go to **Settings** > **General** > **About** > **Certificate Trust Settings**.
6. Under **Enable full trust for root certificates**, toggle **HomeLab Root Certificate** to **ON**.

---

### Android

1. Transfer `HomeLab_Root_CA.pem` (or `.crt`) to your device storage.
2. Open **Settings** > **Security** (or **Security & Privacy**).
3. Tap **More security settings** > **Encryption & credentials**.
4. Tap **Install a certificate** > **CA certificate**.
5. If prompted with a warning, select **Install anyway**.
6. Browse and select your certificate file.

---

### Mozilla Firefox (Optional)

Most modern browsers (Chrome, Edge, Safari, Brave) use the operating system's trust store. However, Firefox can maintain an independent certificate store:

1. Open Firefox and go to **Settings** (`about:preferences`).
2. Search for **Certificates** and click **View Certificates...**.
3. Go to the **Authorities** tab and click **Import...**.
4. Select `HomeLab_Root_CA.pem`.
5. Check the box: **Trust this CA to identify websites**.
6. Click **OK**.

*(Tip: In Firefox, you can also set `security.enterprise_roots.enabled` to `true` in `about:config` so Firefox automatically trusts certificates from your OS store).*

---

## 3. Verification

Once imported, visit any service with a certificate issued by HomeLab Cert Manager. The browser address bar should now display a secure lock icon without any warnings:

![Secure Lock](https://raw.githubusercontent.com/cbrosius/homelab_cert_manager/main/static/screenshots/dashboard_dark.png)

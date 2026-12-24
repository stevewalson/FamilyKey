# FamilyKey: TOTP Generator

A small, private, browser-based application for creating and displaying
time-based one-time passwords (TOTP). Its main use is remote identity
verification between people who know and trust each other, such as friends or
family members who do not live together.

For example, one person can share an authenticator setup with another person.
Later, if one person needs to confirm that the other is really who they claim
to be, they can ask for the current six-digit TOTP code. Because both people
may generate codes from the same secret, this should be used only for an agreed
identity-verification purpose.

The app implements RFC 6238 with HMAC-SHA1, six-digit codes, and a 30-second
lifetime. It also creates and imports standard `otpauth://` QR codes.

## Why This App Was Created

Most authenticator tools require an app store, a cloud account, or a third-party
service. This project was created to provide a transparent, local alternative:

- The secret key and TOTP codes are generated in the browser.
- No code, secret, account name, or network request leaves the device.
- It works offline once the page has been loaded.
- There are no dependencies or external QR libraries.
- The HTML, CSS, QR encoder/decoder, and TOTP implementation are kept in one
  file: `index.html`.

This makes the app suitable for a private identity check between two trusted
people, as well as for privacy-conscious demonstrations and testing.

## Possible Use Cases

The main use case is confirming identity remotely:

1. The two people agree privately on the purpose of the shared TOTP setup.
2. One person creates the issuer and account details and shares the QR code or
   Base32 secret through a trusted channel.
3. The other person enrolls the secret in an authenticator or TOTP tool.
4. When identity needs to be confirmed, the requester asks for the current
   six-digit code.
5. The responder gives the code, and it expires after 30 seconds.
6. The requester confirms that the code matches the setup or the code generated
   by their own copy.

Other reasonable uses include:

- Confirming who is speaking by message or phone when people do not meet often.
- A family agreement for a private emergency or recovery check.
- Testing a TOTP identity-verification workflow for a family app or private
  project.
- Generating temporary TOTP credentials for a local lab or test account.

This app is not a password manager and is not a recovery account service.
Sharing a TOTP secret means everyone who has it can generate valid codes, so
use it only with someone you explicitly trust.

> **Security cautions:** TOTP proves possession of a shared secret, not a person's
> true identity. Anyone who obtains the secret or can intercept an exported QR
> code can generate valid codes. Never ask for a code over an untrusted channel,
> and never treat a TOTP code as sufficient proof when speaking with a stranger.

> For a real personal account, each person should normally have their own
> authenticator enrollment. The shared setup described here is for a mutually
> agreed personal or family verification arrangement, not a replacement for
> account-provider authentication and recovery controls.

## Features

- Cross-platform authenticator (Desktop / Mobile).
- Works entirely offline (no network communication).
- Secure random Base32 secret generation using `window.crypto.getRandomValues`.
- Live six-digit TOTP code with a shrinking circular countdown.
- Standard TOTP QR code containing the issuer, account, secret, SHA1 algorithm,
  six digits, and 30-second period.
- Download the QR code as a PNG.
- Copy the secret key to Clipboard.
- Import a PNG QR code previously downloaded by this app.
- Strict checks for supported QR fields and key size.
- Responsive layout for desktop and mobile browsers.

## Requirements

- A modern browser with Web Crypto API support.
- JavaScript enabled.
- A browser that supports HTML Canvas and the Web Crypto API.

The app has no external network dependencies and can usually be opened directly
by double-clicking `index.html`.

## Run It

### Option 1: Open Directly

Double-click `index.html` to open it in the default browser. It has also been
confirmed to work in Microsoft Edge, and should work in current versions of
Chrome, Firefox, and Safari.

The app does not require installation or an internet connection after the file
has been opened. If `ERR ERR` appears or QR generation does not work in a
particular browser, serve the app through localhost instead.

### Option 2: Use an IDE Live Server

In VS Code or another IDE with a live-server extension:

1. Install an extension such as **Live Server**.
2. Open the project folder.
3. Right-click `index.html`.
4. Choose **Open with Live Server** or the IDE's equivalent command.

The IDE will open the app in a local browser address, usually
`http://127.0.0.1:5500` or `http://localhost:5500`. Stop the live server from
the IDE when it is no longer needed.

## How to Use It

1. Open the app and enter an **Issuer**.
   - This is a friendly name for the person, organization, or service.
   - Example: `Smith Family`.
2. Enter an **Account**.
   - This identifies the account or person for whom the code is for.
   - Example: `Recovery`.
3. Keep or replace the automatically generated **Secret Key**.
   - The secret is 20 random bytes encoded as a 32-character Base32 value.
   - To create a new key, choose **New Secret**.
4. Use the generated code or QR key with the intended authenticator.

### Download a QR Code

Choose **Download QR**. The PNG filename is based on the issuer and account.
Send the PNG only through a private, trusted channel, such as handing your phone
to a trusted person or using an agreed secure transfer method.

### Copy the Secret Key

Choose **Copy Key** to copy the Base32 value to the clipboard. This is useful for
manual enrollment, but treat the copied text as sensitive. Clear the clipboard
after entering the key if that is appropriate for the device.

### Import a QR Code

Choose **Import QR PNG**, select a PNG downloaded by this app (1 MB maximum),
and the issuer, account, and secret fields will be restored.

Importing is intentionally limited to:

- PNG images no larger than 512 by 512 pixels.
- TOTP secrets of exactly 20 bytes.
- HMAC-SHA1.
- Six-digit codes.
- 30-second periods.

## Recommended Authenticator Apps

The QR code and Base32 secret use a standard TOTP format, so they work with
reputable authenticator apps on both Android and iOS. The apps below are
established choices:

| App | Android | iOS | Strengths |
| --- | --- | --- | --- |
| [Microsoft Authenticator](https://www.microsoft.com/security/mobile-authenticator-app) | Yes | Yes | Simple setup, cloud backup options, and wide account support |
| [Google Authenticator](https://support.google.com/accounts/answer/1066447) | Yes | Yes | Minimal interface and broad compatibility |
| [2FAS](https://2fas.com/) | Yes | Yes | Open-source, privacy-focused, with backup and sync options |
| [Ente Auth](https://ente.io/auth/) | Yes | Yes | Open-source, end-to-end encrypted backup and cross-device sync |

Choose one app and keep its backup or recovery settings safe. App backup and
sync features make migration easier, but they can also grant access to saved
secrets, so protect the account protecting the backup.

When enrolling the setup:

1. Open the authenticator app on the trusted person's phone.
2. Choose **Add account**, **Add entry**, or **Scan QR code**.
3. Scan the downloaded QR PNG or enter the displayed Base32 secret manually.
4. Confirm that the app shows a six-digit code with a 30-second countdown.
5. Keep the setup on the intended devices only, and do not share recovery
   credentials with strangers.

## Remote Identity Verification With Someone Close

This app is intended for two trusted people who are not physically together.
For example, one person asks, "Please send me the current six-digit TOTP code,"
and the other person reads the code from their authenticator or copy of this
app. The code should be requested and sent only for a purpose they agreed on
beforehand.

Before sharing, agree on the relationship and purpose, and follow these
safeguards:

1. Confirm that the other person understands the secret grants code-generating
   capability.
2. Enter names that are meaningful to both of you.
3. Use **Download QR** or **Copy Key**, not an image posted to social media or a
   public shared folder.
4. Share the setup through a private channel and independently confirm who is
   receiving it when possible.
5. Enroll it in both trusted devices only if both people are authorized.
6. Ask for the code in an existing private conversation and verify it promptly.
   It changes every 30 seconds and should not be reusable.
7. Keep the device clock accurate. TOTP is time-based and may fail if the clock
   differs significantly from the correct time.
8. Protect exported QR PNGs and copied secrets. Delete copies you no longer need.
9. If a secret may have been exposed, stop using it and generate a **New Secret**
   immediately.

The app does not save the secret, issuer, or account. Refreshing or closing the
page discards the current in-memory setup and creates a new secret on the next
load. Download or save the QR through a secure process before closing if the
setup must be retained.

## Browser Compatibility

No installation is required. `index.html` can be opened directly with Microsoft
Edge and most modern desktop browsers, including Chrome, Firefox, and Safari.
Mobile browsers can open the page, although transferring and scanning the
downloaded QR PNG may be easier on a phone or tablet with desktop transfer
tools.

If a browser blocks local Web Crypto features, open `index.html` in VS Code or
another IDE and use **Live Server** or the IDE's local preview option. This is
usually unnecessary in Microsoft Edge and browsers that already work when the
file is opened directly.

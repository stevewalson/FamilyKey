# FamilyKey

A simple, offline TOTP generator. It creates six-digit codes that change every
30 seconds. Your secret stays in the browser; it is not sent to a server.

## When FamilyKey can help

Set up the same secret with trusted family or friends in advance. If someone
unexpectedly calls or messages claiming to be one of them, ask them to provide
the current OTP in the authentificator app you're using (don't reveal yours). This confirms they have the shared secret.

## Download and open the app

1. On the project page, click **Code** → **Download ZIP**.
2. Extract the ZIP file.
3. Open `index.html` in a browser. No installation is needed.

You can also download just `index.html` from the project page and open that
file. If your browser blocks a feature, open the folder with VS Code and use
the **Live Server** extension.

## Use it

1. Enter an **Issuer** and **Account**.
2. Keep the generated secret, or click **New Secret** for another one.
3. Click **Download QR** and scan the image with a TOTP authenticator, or click
   **Copy Key** to enter the secret manually.
4. Read the six-digit code here or in your authenticator. It refreshes every
   30 seconds.

**Download QR** saves your setup as an image; it does not download the app.
Use **Import QR** to load a QR image previously downloaded by this app.


## Recommended authenticator apps

These apps support standard TOTP QR codes and are available for both Android
and iPhone (iOS). Install them from your phone's official app store:


- [Google Authenticator](https://support.google.com/accounts/answer/1066447) —
  Android and iOS.
- [2FAS Auth](https://2fas.com/download/) — Android and iOS.
- [Ente Auth](https://ente.io/auth/) — Android and iOS.

## Keep your secret private

Anyone with the secret or QR code can generate your codes. The app does not save your setup. Keep the QR image or secret somewhere secure if you will need it again; otherwise, delete the downloaded QR image after you and the other person have added it to your authenticator apps. This is not a replacement for usual multi-factor authentication.

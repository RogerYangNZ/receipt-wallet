# Receipt wallet

**[Open the app](https://rogeryangnz.github.io/receipt-wallet/)**

A phone app for receipts, warranties and membership cards. This repository holds the app and one
encrypted login file. Receipts, cards and photos live in a separate private repository.

## First-time setup
1. Create a [fine-grained access key](https://github.com/settings/personal-access-tokens/new) for `my-receipts` and `receipt-wallet` only, with **Contents: Read and write**.
2. Open the app, paste the key, and choose an email and a long password.
3. iPhone: Share > Add to Home Screen. Android: menu > Install app.

On any other device, open the link and log in with the email and password.

## How the login works
There is no login server. The access key is encrypted with a key derived from the email and password
(PBKDF2-SHA256, 1,000,000 rounds, then AES-256-GCM) and saved here as `login.json`. That file is public,
so the password must be long and not used anywhere else. There is no reset email: if the password is
forgotten, make a new access key and set a new login. Receipts are not affected.

If a password leaks or a device is lost, revoke the access key on GitHub. Older versions of
`login.json` stay in this repository's history, so changing the password alone is not enough.

## Files in the private repository
- `receipts/<year>/<date>-<store>-<id>.json`
- `cards/<name>-<id>.json`
- `folders/<id>.json`: a folder's name. Each receipt records the id of its folder.
- `files/<year>/<id>.jpg` or `.pdf`

Deleted receipts remain in that repository's git history.

## Bundled libraries
JsBarcode 3.11.6 (MIT), PDF.js 3.11.174 (Apache 2.0), Tesseract.js 5.1.1 (Apache 2.0).

# Revolut Helper

[Hrvatski](README.hr.md) · [Open the web app](https://darius-arch-design.github.io/revolut-helper/)

Revolut Helper turns a Croatian HUB3 (PDF417) barcode into a payment QR code you can scan in Revolut. It works with bills, payment slips, quotes and pro forma invoices that include this barcode. It carries over the Croatian payment model and reference number, so you don't have to retype them.

## Screenshots

| 1. Scan a bill | 2. Check the details | 3. Use the QR code |
| :---: | :---: | :---: |
| <img src="docs/screenshots/01-scan-bill.webp" alt="Start screen with options to upload an image or PDF or scan with the camera" width="220"> | <img src="docs/screenshots/02-review-details.webp" alt="Review screen with the demo payee, IBAN, amount and payment reference" width="220"> | <img src="docs/screenshots/03-qr-options.webp" alt="Generated QR with options to save or share it, download it, or open Revolut" width="220"> |

These screenshots show a fictional bill. Do not use the demo QR for a transfer.

## How to use it

1. Upload a photo or PDF of the document, or scan its barcode with your camera.
2. Check the recipient, IBAN, amount and payment reference against the original document.
3. Scan the generated QR in Revolut. You can also save or share it as an image. Check the transfer details and any displayed fee before confirming.

The QR workflow was tested with a real transfer on Revolut for iPhone, including the payment reference. A real quote was also tested both by uploading its PDF and by scanning its barcode with the camera. Both methods filled in the transfer details in Revolut; no second payment was sent. The app interface is in Croatian.

If you prefer to enter the details yourself, expand **Ručni unos u Revolutu** (Manual entry in Revolut) and copy each field separately. In Revolut, paste the payment model and reference number into **Reference**, below the amount, not into the IBAN field.

The bill is read and the QR code is generated in your browser. This is an independent project, not affiliated with Revolut. It does not connect to your account or initiate transfers.

## Technical details

This static web app runs on GitHub Pages and includes a PWA manifest and service worker. It uses ZXing and PDF.js to read barcodes and qrcode.js to generate UTF-8 EPC payment QR codes (version 001 when the BIC is known, otherwise 002).

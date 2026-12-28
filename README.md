# Revolut Helper

[Hrvatski](README.hr.md) · [Open the web app](https://darius-arch-design.github.io/revolut-helper/)

Revolut Helper turns the HUB3 barcode on a Croatian bill or payment slip into a payment QR code you can scan in Revolut. It carries over the Croatian payment model and reference number, so you don't have to retype them.

## How to use it

1. Upload a photo or PDF of the bill, or scan its barcode with your camera.
2. Check the recipient, IBAN, amount and payment reference against the original bill.
3. Scan the generated QR in Revolut. You can also save or share it as an image. Check the transfer details and any displayed fee before confirming.

The QR workflow was tested with a real transfer on Revolut for iPhone, including the payment reference. The app interface is in Croatian, and the input barcode format is Croatian HUB3 (PDF417).

If you prefer to enter the details yourself, expand **Ručni unos u Revolutu** (Manual entry in Revolut) and copy each field separately. In Revolut, paste the payment model and reference number into **Reference**, below the amount, not into the IBAN field.

The bill is read and the QR code is generated in your browser. This is an independent project, not affiliated with Revolut. It does not connect to your account or initiate transfers.

## Technical details

This static web app runs on GitHub Pages and includes a PWA manifest and service worker. It uses ZXing and PDF.js to read barcodes and qrcode.js to generate UTF-8 EPC payment QR codes (version 001 when the BIC is known, otherwise 002).

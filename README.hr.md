# Revolut Helper

[English](README.md) · [Otvori aplikaciju](https://darius-arch-design.github.io/revolut-helper/)

Pretvori hrvatski HUB3 barkod (PDF417) u QR kod za plaćanje u Revolutu. Aplikacija radi s računima, uplatnicama, ponudama i predračunima koji imaju taj barkod te prenosi model i poziv na broj bez ručnog prepisivanja.

## Snimke zaslona

| 1. Očitaj račun | 2. Provjeri podatke | 3. Upotrijebi QR kod |
| :---: | :---: | :---: |
| <img src="docs/screenshots/01-scan-bill.webp" alt="Početni zaslon s opcijama za učitavanje slike ili PDF-a i očitanje kamerom" width="220"> | <img src="docs/screenshots/02-review-details.webp" alt="Pregled primatelja, IBAN-a, iznosa i reference s testnog računa" width="220"> | <img src="docs/screenshots/03-qr-options.webp" alt="Generirani QR s opcijama za spremanje, dijeljenje, preuzimanje i otvaranje Revoluta" width="220"> |

Na snimkama je izmišljeni račun. Testni QR nije za uplatu.

## Kako koristiti

1. Odaberi sliku ili PDF dokumenta ili očitaj barkod kamerom.
2. Usporedi primatelja, IBAN, iznos, model i poziv na broj s izvornim dokumentom.
3. Očitaj generirani QR u Revolutu i prije potvrde provjeri podatke i prikazanu naknadu. QR možeš i spremiti ili podijeliti kao sliku.

QR postupak potvrđen je stvarnom uplatom u Revolutu na iPhoneu, s prenesenim modelom i pozivom na broj. Na stvarnoj ponudi isprobano je i učitavanje PDF-a i očitanje kamerom: u oba su slučaja podaci prikazani u Revolutu, bez ponovne uplate.

Ako ti zatreba ručni unos, u aplikaciji otvori **Ručni unos u Revolutu** i kopiraj podatke zasebno. Model i poziv na broj idu u polje **Referenca** ispod iznosa, ne u IBAN.

Očitanje računa i izrada QR koda odvijaju se na uređaju. Revolut Helper nije povezan s Revolutom i ne šalje naloge niti izvršava uplate.

## Tehnički

Statička web-aplikacija za GitHub Pages, s PWA manifestom i service workerom. Za očitanje koristi ZXing i PDF.js, a za izradu QR koda qrcode.js. Izlaz je EPC QR u UTF-8: verzija 001 s BIC-om kada je poznat, odnosno 002 kada nije.

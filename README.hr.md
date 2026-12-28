# Revolut Helper

[English](README.md) · [Otvori aplikaciju](https://darius-arch-design.github.io/revolut-helper/)

Očitaj HUB3 barkod s hrvatskog računa i pripremi QR kod za plaćanje u Revolutu.

1. Odaberi sliku ili PDF računa ili očitaj barkod kamerom.
2. Provjeri primatelja, IBAN, iznos i poziv na broj.
3. Očitaj generirani QR u Revolutu i prije potvrde provjeri podatke i prikazanu naknadu. QR možeš i spremiti ili podijeliti kao sliku.

QR postupak potvrđen je stvarnom uplatom u Revolutu na iPhoneu, s prenesenim modelom i pozivom na broj. Ako ti zatreba ručni unos, u aplikaciji otvori **Ručni unos u Revolutu** i kopiraj podatke zasebno. Model i poziv na broj idu u polje **Referenca** ispod iznosa, ne u IBAN.

Očitanje računa i izrada QR koda odvijaju se na uređaju. Revolut Helper nije povezan s Revolutom i ne šalje naloge niti izvršava uplate.

## Tehnički

Statička web-aplikacija za GitHub Pages, s PWA manifestom i service workerom. Za očitanje koristi ZXing i PDF.js, a za izradu QR koda qrcode.js. Izlaz je EPC QR u UTF-8: verzija 001 s BIC-om kada je poznat, odnosno 002 kada nije.

# TiniDrop

[English](README.md) · [Español](README.es.md) · [Português](README.pt.md) · **Deutsch** · [Français](README.fr.md) · [العربية](README.ar.md) · [日本語](README.ja.md)

Datenräume und nachverfolgte Links für Fundraising und Deals.

TiniDrop ist ein gehostetes Pitch- und Datenraum-Produkt aus Würzburg, Deutschland. Ein Gründer sendet ein Pitch Deck, ein Angebot oder einen Due-Diligence-Ordner und sieht dann, wer es geöffnet hat, welche Seiten gelesen wurden und ob unterschrieben wurde. Seitenanalysen, Signaturen, NDAs und Investor-Links liegen in einem Konto. Wenn der Pitch eine Seite statt eines PDFs sein soll, hostet dasselbe Konto HTML und ZIP.

**[tinidrop.com](https://tinidrop.com)** · Würzburg, Deutschland · Englisch, Spanisch, Portugiesisch, Deutsch, Französisch, Arabisch, Japanisch

<p align="center">
  <img src="assets/homepage.png" alt="TiniDrop-Startseite" width="820" />
</p>

## Datenräume

Datenräume gibt es ab Pro, mit 3 Räumen. Pro Max bietet unbegrenzte Räume und Berechtigungen auf Dateiebene, mit Ordnern, schriftlichem Q&A, einem Audit-Log und Deal-Aufgaben. Der Raum ist für die Due Diligence von Seed bis Series A gedacht, zu einem veröffentlichten Preis, aus demselben Konto, das bereits das Pitch Deck gesendet hat. Pro Max hat eine 14-tägige kostenlose Testphase.

## Nachverfolgte Investor-Links

PDFs, Pitch Decks, Angebote und Verträge öffnen sich im Browser. Der Empfänger lädt keine Datei herunter und legt kein Konto an. Aufrufzahlen gibt es bei Free. Bezahlte Pläne zeigen zusätzlich, wer den Link geöffnet hat und wann, und senden eine E-Mail, wenn die Person zurückkehrt. Pro zeigt zusätzlich die Zeit auf jeder Seite.

<p align="center">
  <img src="assets/scene-link.png" alt="Einen teilbaren Link kopieren" width="520" />
</p>

## Signaturen und Sperren

Solo kann eine Signatur verlangen, bevor sich die Datei öffnet. Pro bietet zusätzlich Mehrparteien-Signaturen und ein NDA, das der Betrachter akzeptiert, bevor sich die Datei öffnet. Passwort, Nur-Ansicht, Wasserzeichen, E-Mail-Erfassung und Schutz vor Screenshots liegen auf demselben Link.

<p align="center">
  <img src="assets/scene-pdf.png" alt="Ein Dokument im Browser lesen" width="520" />
</p>

## Pitch-Seiten

Ein Ordner mit Dateien wird als Ganzes hochgeladen. HTML und ein ZIP mit `index.html` werden zu einer Live-Website auf `*.tinidrop.app`. Eine eigene Domain für Websites gibt es ab Starter, für Dokumente ab Pro. Ein statischer Build ist eine gehostete Demo: HTTPS, kein Git, kein CI.

<p align="center">
  <img src="assets/scene-upload.png" alt="Eine Datei vom Schreibtisch hochladen" width="520" />
</p>

Solo und höhere Pläne erhalten außerdem eine API, Webhooks und Datei-Anfrage-Links, damit die Gegenseite eine Datei ohne Konto zurücksenden kann. Es gibt eine [CLI](https://github.com/TiniDrop/cli) und die [API-Dokumentation](https://tinidrop.com/api-docs).

## Preise

Monatliche Preise des aktuellen Produkts. Jährliche Abrechnung gibt es auf der Website. Keine Karte für Free. Dateien werden in der EU gespeichert.

| Plan | Preis | Enthält |
| --- | --- | --- |
| **Free** | $0 | 5 MB pro Datei, 1 Datei + 1 Website, 30-Tage-Links, QR, Aufrufzahlen, PDF/HTML im Browser |
| **Starter** | $7 | Dauerhafte Links, kein TiniDrop-Branding, 25 MB, wer angesehen hat, E-Mail-Benachrichtigungen, eigene Domain für Websites |
| **Solo** | $15 | Passwort, Download deaktivieren, eSign-Pflicht, benutzerdefinierter URL-Slug, API, Webhooks, Datei-Anfragen, 75 MB |
| **Pro** | $35 | Datenräume (3), Seitenanalysen, NDA, Wasserzeichen, Mehrparteien-eSign, eigene Domain für Dokumente, 5 Team-Plätze |
| **Pro Max** | $99 | Unbegrenzte Datenräume, Berechtigungen auf Dateiebene, Audit-Log, Q&A, Schutz vor Screenshots, 10 Team-Plätze, 14-tägige kostenlose Testphase |

[Vollständiger Vergleich](https://tinidrop.com/pricing)

## Öffentliche Repositories

Das Produkt selbst ist privat. Dies sind die öffentlichen Teile.

| Repo | |
| --- | --- |
| [TiniDrop](https://github.com/TiniDrop/TiniDrop) | Dieses Profil |
| [cli](https://github.com/TiniDrop/cli) | `tinidrop deploy ./dist` |
| [brand](https://github.com/TiniDrop/brand) | Logo und Farbe |
| [templates](https://github.com/TiniDrop/templates) | HTML zum Zippen und Hosten |
| [examples](https://github.com/TiniDrop/examples) | Sweet-Delights-Website und ein Beispiel-NDA |
| [security](https://github.com/TiniDrop/security) | So melden Sie eine Sicherheitslücke |

## Kontakt

[hello@tinidrop.com](mailto:hello@tinidrop.com) · [tinidrop.com](https://tinidrop.com) · [API](https://tinidrop.com/api-docs) · [LinkedIn](https://linkedin.com/company/tinidrop) · [X](https://x.com/tinidrophq) · [Instagram](https://www.instagram.com/tinidrop/) · [Facebook](https://www.facebook.com/p/TiniDrop-61590698865356/)

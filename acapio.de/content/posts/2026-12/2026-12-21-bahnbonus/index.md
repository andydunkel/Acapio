---
title: "BahnBonus-Phishing: 12.500 Punkte retten, Kreditkarte verlieren"
params:
  author: Andy
date: "2026-12-21"
draft: false
featured: true
toc: true
tags:
  - "Phishing"
  - "BahnBonus"
  - "Deutsche Bahn"
  - "Kreditkartenbetrug"
categories:
  - "Phishing"
thumbnail: "phishing.webp"
url: "posts/2026-12-21-bahnbonus"
summary: "Eine gefälschte BahnBonus-Mail warnt vor dem Verfall von 12.500 Punkten. Die angebliche Prämie führt zu einem Formular für Kreditkartendaten und Mobilnummer. Screenshots, Warnzeichen und SendGrid-Header im Check."
---

**12.500 BahnBonus-Punkte verfallen noch heute!** Das behauptet eine gefälschte Mail im Namen der Deutschen Bahn. Wer seine angebliche Prämie retten möchte, landet auf einer nachgebauten Bahn-Seite. Dort wartet ein kostenloser 100-Euro-Gutschein – gegen vollständige Kreditkartendaten. Juhu, endlich ein Bonusprogramm, bei dem vor allem die Datensammler profitieren. 🎣

## Die Mail: Bitte einsteigen, die Punkte fahren ab

Am 21. Dezember 2026 erreicht uns die Nachricht mit dem Betreff **„Ihr BahnBonus-Konto: 12.500 Punkte verfallen am 21.12.2026“**. Als Absender erscheint **„Bahn.de“ mit `newsletter@bahnbonus.de`**. Das ist die angezeigte Absenderangabe, kein Beleg für einen Versand durch die Bahn. Ihr Name und ihre Gestaltung werden hier als Vertrauenskulisse missbraucht.

Der sichtbare Mailtext einschließlich Schaltfläche lautet:

> Sehr geehrte Damen und Herren,
>
> wir möchten Sie daran erinnern, dass Ihre 12.500 BahnBonus-Punkte am 21.12.2026 verfallen.
>
> Lösen Sie Ihre Punkte noch rechtzeitig ein – zum Beispiel für Prämien, Gutscheine oder Upgrades.
>
> Die Einlösung dauert nur wenige Minuten. Wir würden uns freuen, wenn Sie Ihre Prämie sichern.
>
> Punkte einlösen
>
> Mit freundlichen Grüßen
> Ihr bahn.de-Team
> Deutsche Bahn AG

![Gefälschte BahnBonus-Mail mit dem Betreff „Ihr BahnBonus-Konto: 12.500 Punkte verfallen am 21.12.2026“ und roter Schaltfläche „Punkte einlösen“](/posts/2026-12-21-bahnbonus/email.webp)

Im HTML folgen echte Bahn-Links zu Datenschutz, Impressum und Kontakt. Ausgerechnet **„Punkte einlösen“** führt jedoch zum Kurzlink `hxxps://is[.]gd/g4BYr0`. Ein seriöser Fußbereich als Begleitschutz für den falschen Ausgang.

## 100 Euro gratis, einmal die Karte komplett bitte 💳

Die dokumentierte Website unter `74-148-64-5[.]cprapid[.]com` trägt DB-Logo, Navigation und ein Zugfoto – praktischerweise noch mit **iStock-Wasserzeichen**. Für den großen Markenauftritt hat es gereicht, für das Bild offenbar nicht.

![Nachgebaute BahnBonus-Prämienseite auf einer cprapid.com-Subdomain mit 12.500 Punkten, Gutscheinauswahl und iStock-Wasserzeichen im Zugfoto](/posts/2026-12-21-bahnbonus/step1.webp)

Aus 12.500 Punkten soll ein **100-Euro-eVoucher** werden. Die anschließende Seite nennt **0,00 Euro Bearbeitungsgebühr** und bezeichnet die Prämie als **„Gratis“**. Dann folgt der entscheidende Satz:

> Bitte geben Sie Ihre Kartendaten und Mobilnummer ein, um die Prämie zu erhalten.

Verlangt werden **Name auf der Karte, Mobilnummer, Kartennummer, Ablaufdatum und CVC**, also der Sicherheitscode der Karte. Die gemeldete Formularadresse lautet entschärft:

`hxxps://74-148-64-5[.]cprapid[.]com/app/kasse.php`

![Gefälschtes BahnBonus-Formular für einen angeblich kostenlosen 100-Euro-eVoucher mit Feldern für Karteninhaber, Mobilnummer, Kartennummer, Ablaufdatum und CVC](/posts/2026-12-21-bahnbonus/step2.webp)

**Punkte einlösen wird hier zum Vorwand, Zahlungsdaten abzufragen: Phishing.** Die fremde Domain und die vollständige Kartenabfrage für eine angeblich kostenlose Prämie sind die zentralen Warnzeichen. Ein Häkchen zur DSGVO macht daraus keinen Datenschutz. Es dekoriert nur den Datenhunger.

Auch der Fahrplan der Fälschung wackelt: In der Mail verfallen die Punkte am **21. Dezember**, auf der Prämienseite am **23. Dezember**. Dort wird eine Gutschrift „sofort nach Bestätigung“ versprochen, im Kartenformular dagegen „innerhalb von 48 Stunden“. Selbst der erfundene Bonus hat Verspätung.

## Die falsche Bahn fährt mit SendGrid

Verschickt wurde die Mail offenbar über **SendGrid**, einen Dienst für den E-Mail-Versand. Darauf weisen der Rücksendepfad unter `sendgrid.net` und mehrere SendGrid-Kennungen hin. Unser Mailserver hat außerdem eine gültige digitale Signatur, kurz **DKIM**, für `sendgrid.net` erkannt.

Die Signatur gehört damit zu SendGrid, nicht zu `bahnbonus.de`. [SendGrid verwendet diese Standarddomain, wenn keine passende eigene Domain hinterlegt ist](https://www.twilio.com/docs/sendgrid/ui/account-and-settings/troubleshooting-sender-authentication). Ein digital unterschriebener Köder bleibt trotzdem ein Köder. Wer den Versand ausgelöst hat, verraten die Angaben nicht.

Unser Spamfilter war von der ganzen Bahn-Kulisse jedenfalls wenig beeindruckt: **`X-Spam: Yes`**. Immerhin einer, der hier rechtzeitig die rote Fahne hebt.

## Was tun? Punkte in der App prüfen, Karte bei der Bank sperren

* **Mail-Link liegen lassen.** Punkte und Prämien direkt in der selbst geöffneten BahnBonus-App oder über das selbst aufgerufene DB-Kundenkonto prüfen. Die Bahn warnt ausdrücklich davor, [auf verdächtigen Seiten persönliche Daten oder Zahlungsinformationen einzugeben](https://www.bahn.de/info/sonderkommunikation-phishing).
* **Kartendaten schon eingegeben?** Sofort die Bank beziehungsweise den Kartenaussteller über einen bekannten offiziellen Kontakt erreichen und die Karte sperren lassen. Umsätze kontrollieren, unberechtigte Buchungen melden und Nachricht sowie Screenshots für eine Anzeige sichern. Auch die [Polizei empfiehlt bei abgegriffenen Kartendaten die sofortige Sperrung](https://www.polizei-beratung.de/aktuelles/detailansicht/was-ist-quishing).
* **Keine weiteren Freigaben bestätigen.** Keine SMS-Codes weitergeben und keine angebliche Bonusprüfung in der Banking-App freigeben. Falls auch ein Passwort eingegeben wurde, dieses beim echten Dienst ändern – ebenso überall, wo dasselbe verwendet wird.

Die wichtigste Schutzmaßnahme: **Den Punktestand über den eigenen Zugang prüfen, statt einer Mail zur „Kasse“ zu folgen.** Ein Gutschein, der zuerst den Sicherheitscode der Kreditkarte braucht, hat seinen Bonus ziemlich einseitig verteilt.

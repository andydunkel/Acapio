---
title: "Firma richtig, Bank falsch: Weihnachtsphishing von der angeblichen Spreewaldbank"
params:
  author: Andy
date: "2026-12-24"
draft: false
featured: true
toc: true
tags:
  - "Phishing"
  - "Spreewaldbank"
  - "Onlinebanking"
categories:
  - "Phishing"
thumbnail: "spreewald.webp"
url: "posts/2026-12-24-spreewaldbank"
summary: "Ein personalisiertes Schreiben im Namen der Spreewaldbank fordert unsere Firma zur Prüfung von Buchungen auf. Nur haben wir dort kein Konto. Hinter der überzeugenden Gestaltung wartet eine gefälschte Banking-Anmeldung."
---

Die angebliche **Spreewaldbank** kennt unseren Firmennamen und möchte unseren Zahlungsverkehr prüfen. Beeindruckend persönlich, ordentlich gestaltet und mit konkreter Frist. Ein Detail fehlt allerdings: **Wir haben dort überhaupt kein Konto.** Unsere Firma ist bei einer Sparkasse, die nicht einmal im Spreewald liegt. Für die Kundendaten hat die Recherche gereicht, für die Kundenbeziehung leider nicht. 🎄

## Frohe Weihnachten, bitte die Buchungen erklären

Das auf den **24. Dezember 2026** datierte Schreiben trägt unseren korrekten Firmennamen, das Banklogo und die Überschrift **„Prüfung Ihres Zahlungsverkehrs“**. Die sichtbare Einleitung lautet:

> Sehr geehrte Kunden,
>
> bei der turnusmäßigen Prüfung Ihrer Geschäftsbeziehung mit der Spreewaldbank eG benötigen wir zu einzelnen Buchungen eine kurze Zuordnung. Die betreffenden Zahlungen sehen Sie nach der sicheren Anmeldung. Prüfen Sie Ihre Kontaktdaten und beschreiben Sie den wirtschaftlichen Hintergrund jeder Buchung in einem kurzen Satz. Bitte führen Sie die Prüfung innerhalb von 72 Stunden durch.

![Gefälschtes Schreiben im Namen der Spreewaldbank mit korrektem Firmennamen, geschwärzter Anschrift und Aufforderung zur Prüfung des Zahlungsverkehrs](/posts/2026-12-24-spreewaldbank/mail_1.webp)

Weiter unten wird es minutengenau: **Bis zum 27. Dezember 2026, 10:27 Uhr** soll alles erledigt sein. Der Button heißt „Buchungen jetzt prüfen“. Zwischen Bescherung und Feiertagsfrühstück ist offenbar noch Platz für eine erfundene Bankprüfung.

![Frist bis zum 27. Dezember 2026 um 10:27 Uhr und Schaltfläche „Buchungen jetzt prüfen“ im gefälschten Bankschreiben](/posts/2026-12-24-spreewaldbank/mail_2.webp)

Das ist durchaus gut gemacht: verständliches Deutsch, sachlicher Ton und eine Aufgabe, die nach gewöhnlicher Firmenverwaltung klingt. Die persönliche Ansprache verstärkt diesen Eindruck. **Woher die Firmendaten stammen, lässt sich daraus nicht ablesen.** Ein korrekter Name belegt weder einen Datenabfluss noch einen echten Bankkontakt.

Auch der Mail-Absender trägt Bankkostüm: `kundenservice@mail.volksbank-raiffeisenbank.de.05d7.ebourget.com`. Entscheidend ist dabei **`ebourget[.]com`** – der lange Bankname davor ist lediglich eine vorgeschaltete Unteradresse. Laut Mailheadern wurde die Nachricht über **Amazon SES**, einen Versanddienst von Amazon, verschickt. Zum vermeintlichen Banking geht es über das angehängte PDF `Zahlungsverkehr_Pruefung_9WYWDD5Y.pdf`. Besonders raffiniert ist der mitgelieferte „Sicherheitshinweis“: Es sei keine Überweisung erforderlich; PIN, TAN und Kartennummer solle man nur bei Anmeldung beziehungsweise Freigabe eingeben. Das klingt verantwortungsbewusst und macht die gewünschte Dateneingabe scheinbar unbedenklich. **Die Falle liefert ihre eigene Sicherheitsbelehrung gleich mit.** Man möchte schließlich nicht, dass die Zugangsdaten im falschen Feld landen.

## Die Bank steht vorne, die Falle dahinter 🎣

Der dokumentierte Link führt zu einer nachgebauten Banking-Anmeldung unter:

`spreewaldbank[.]de-gewerbe[.]info`

![Nachgebaute Spreewaldbank-Anmeldung unter spreewaldbank.de-gewerbe.info mit Feldern für VR-NetKey oder Alias und PIN](/posts/2026-12-24-spreewaldbank/phishing_1.webp)

Logo, Farben und Loginformular passen zur Bankkulisse. Die Internetadresse verrät den Trick: Die eigentliche Domain lautet **`de-gewerbe[.]info`**. „spreewaldbank“ ist lediglich eine vorgeschaltete Unteradresse, eine sogenannte Subdomain. Ein Bankname im Schaufenster macht aus dem Laden noch keine Bank.

Die Seite verlangt **VR-NetKey oder Alias und PIN**, also die Kennung und Geheimzahl fürs Onlinebanking. Genau darauf zielt **Phishing**: Menschen mit einer glaubwürdigen Geschichte zur Preisgabe ihrer Zugangsdaten zu bringen. Der Name der echten Spreewaldbank wird dafür als Tarnung missbraucht.

Im Schreiben wird außerdem eine mögliche **TAN**, eine Freigabenummer, angekündigt. Damit wirkt eine spätere Freigabe schon vorab wie ein normaler Teil der Prüfung. Eine tatsächliche TAN-Abfrage zeigt der vorliegende Screenshot allerdings nicht.

Auch die dokumentierte Domainauskunft zeigt einen frischen Auftritt: Sie nennt den **16. Dezember 2026** als Registrierungsdatum von `de-gewerbe[.]info` – acht Tage vor dem Schreiben. Frische Domain, angeblich bestehende Geschäftsbeziehung. Die Kundenbetreuung arbeitet offenbar rückwirkend.

![Domainauskunft zu de-gewerbe.info mit dem Registrierungsdatum 16. Dezember 2026](/posts/2026-12-24-spreewaldbank/whois.webp)

## Was tun? Die eigene Bank selbst aufrufen

* **Den Mail-Link liegen lassen.** Banking über die bekannte App oder eine selbst eingegebene, bekannte Bankadresse öffnen. Genau dazu rät auch die [echte Spreewaldbank in ihren Phishing-Warnungen](https://www.spreewaldbank.de/service/sicherheit/phishing-meldungen.html).
* **Zugangsdaten bereits eingegeben?** Sofort die eigene Bank über einen bekannten offiziellen Kontakt informieren und den Onlinebanking-Zugang sperren lassen. Verdächtige Umsätze melden und Belege sichern.
* **Keine unbekannten Aufträge freigeben.** Weder TANs weitergeben noch angebliche Prüfungen in der Banking-App bestätigen. Die Bank warnt ausdrücklich vor solchen [erschlichenen Freigaben](https://www.spreewaldbank.de/service/sicherheit/phishing-meldungen.html).

**Personalisierung ist kein Echtheitsnachweis.** Unser Firmenname stimmt, die Gestaltung überzeugt – nur die Bankbeziehung ist frei erfunden. Deshalb führt der sichere Weg zum Konto über den eigenen Zugang. Auch wenn die falsche Bank ausgerechnet zu Weihnachten besonders persönliche Post verschickt.

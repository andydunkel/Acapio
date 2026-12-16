---
title: "EasyPark-Phishing: 1,23 Euro offen, Kreditkarte bitte komplett"
params:
  author: Andy
date: "2026-12-13"
featured: true
toc: true
tags:
  - "Phishing"
  - "EasyPark"
  - "Kreditkartenbetrug"
categories:
  - "Phishing"
thumbnail: "phishing.webp"
url: "posts/2026-12-13-easypark"
summary: "Eine gefälschte EasyPark-Mail fordert 1,23 Euro für einen angeblichen Parkvorgang. Die verlinkte Website sammelt Handynummer und Kreditkartendaten – mit Ladebalken, Supportfenster und reichlich Sicherheitstheater."
---

**1,23 Euro** seien beim letzten Parkvorgang offen geblieben, behauptet eine Mail im Namen von EasyPark. Ein kleiner Betrag, schnell erledigt, weiter im Alltag. Genau darauf setzt die Masche: Wer die vermeintliche Parkschuld begleichen möchte, soll seine **Handynummer und vollständigen Kreditkartendaten** abliefern. Der Parkplatz ist hier nur Kulisse. Geparkt werden sollen unsere Daten. 🎣

## 1,23 Euro – dafür macht man doch kein Fass auf?

Die Nachricht trägt den Betreff **„Es ist ein Problem mit Ihrer Zahlung aufgetreten“**. Als Absender erscheint „Easypark“ mit der Adresse `easypark@mail.hotmart.host`. Der sichtbare Kerntext lautet:

> Zahlungsproblem bei Ihrem letzten Parkvorgang
>
> Guten Tag,
>
> leider gab es ein Problem bei der Bezahlung Ihres letzten Parkvorgangs in Höhe von 1,23 EUR.
>
> Bitte gleichen Sie diesen Betrag aus, um die Nutzung unserer Dienste uneingeschränkt fortzuführen.
>
> Jetzt bezahlen

Darunter folgen Hinweise auf Nutzungsbedingungen, Datenschutz und die EasyPark Deutschland GmbH. Die übliche Seriositätsdekoration: Ein kopierter Firmenname soll aus einer fremden Mail plötzlich Kundenservice machen. Die angezeigte Absenderadresse verrät allerdings keine Verbindung zu EasyPark; wer tatsächlich dahintersteckt, sagt das Absenderfeld ohnehin nicht.

Der niedrige Betrag ist geschickt gewählt. Wegen 1,23 Euro prüft man vielleicht weniger gründlich als bei einer dreistelligen Rechnung. Nur verlangt die nächste Seite deutlich mehr als Kleingeld.

## Die Handynummer bekommt ein Gütesiegel

Die Website unter `bumultiuso[.]com` trägt EasyPark-Logo und passende Farben. Die Domain passt ungefähr so gut zum Parkdienst wie ein Fischkutter zur Tiefgarage.

Zunächst soll eine Handynummer zur Kontoverifizierung eingegeben werden. Danach verkündet eine Zwischenseite: **„Verbindung wird verschlüsselt...“** Die Identität werde überprüft und die Zahlungsschnittstelle geladen.

![Nachgebaute EasyPark-Seite auf einer fremden Domain mit Ladebalken und der Behauptung, die Identität werde überprüft](/posts/2026-12-13-easypark/3_webseite_pruefung.webp)

Im nächsten Formular steht die eingegebene Nummer dann als **„Verifizierte Nummer“**. Das sieht eher nach Etikett als nach Prüfung aus: Nummer entgegennehmen, „verifiziert“ davorschreiben, fertig ist das Vertrauenssiegel. Ein Ladebalken trägt schließlich keine Verantwortung.

## Aus der Parkgebühr wird eine Karteninventur 💳

Plötzlich ist die hinterlegte Zahlungsmethode angeblich ungültig. Zur Reaktivierung der automatischen Zahlung verlangt das Formular:

* den Namen auf der Karte,
* die vollständige Kartennummer,
* das Ablaufdatum,
* den Sicherheitscode, auch CVV genannt.

Von den ursprünglichen 1,23 Euro ist hier kaum noch etwas übrig. Jetzt geht es um die komplette Karte. Ein eingeblendeter angeblicher „EasyPark Support“ bestätigt pflichtbewusst, dass eine gültige Kreditkarte eingegeben werden müsse. Kundenservice mit genau einer Lösung: bitte mehr Daten.

Nach Eingabe der Testdaten leuchten grüne Häkchen auf. Anschließend erscheint eine Ladeanzeige mit Mastercard-Logo. Die Kulisse wird also noch einmal aufpoliert.

![Ladeanzeige mit Mastercard-Logo nach dem Absenden des Kartenformulars](/posts/2026-12-13-easypark/6_webseite_credit_check.webp)

Der Blick in die Netzwerkansicht des Browsers zeigt den eigentlichen Vorgang: Die eingegebenen Kartenangaben stehen als Formulardaten in einer Anfrage an `bill.php`. Name, Kartennummer, Ablaufdatum und Sicherheitscode werden gemeinsam übergeben. So schnöde ist der Kern dieser ganzen Parkhausoperette: **Kartendaten einsammeln, Sicherheit vorspielen.**

![Daten werden an den Server der Scammer gesendet](/posts/2026-12-13-easypark/7_daten.webp)

## Was tun? App auf, Mail zu.

Offene Zahlungen selbst in der offiziellen EasyPark-App prüfen und Zahlungsdaten dort verwalten, empfiehlt der [EasyPark-Hilfebereich](https://easyparkde.zendesk.com/hc/en-us/articles/20751663093404-How-can-I-identify-and-handle-a-scam-or-phishing-attempt). Den Link aus der verdächtigen Mail liegen lassen.

Bereits Kartendaten eingegeben? **Sofort Bank beziehungsweise Kartenaussteller über die bekannte offizielle Nummer kontaktieren und die Karte sperren lassen.** Auch EasyPark rät bei weitergegebenen Zahlungsdaten zum [sofortigen Kontakt mit der Bank](https://www.easypark.com/de/so-erkennst-du-betrug). Weitere vermeintliche Prüfungen abbrechen und keine Zahlungsfreigaben bestätigen.

Die wichtigste Schutzmaßnahme: Zahlungsprobleme direkt in der App klären. Die Parkgebühr beträgt angeblich 1,23 Euro. Wie teuer die Kreditkarte danach wird, steht vorsichtshalber nicht dabei.

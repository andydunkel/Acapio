---
title: "Phishing im Namen von Red Points: Musikrechte als Köder für den Google-Login"
params:
  author: Andy
date: "2026-12-19"
draft: false
featured: true
toc: true
tags:
  - "Phishing"
  - "YouTube"
  - "Google"
  - "Red Points"
categories:
  - "Scam"
thumbnail: "phishing.webp"
url: "posts/2026-12-19-redpoints"
summary: "Phishing-Warnung: Eine Mail von claims@redpoints.red behauptet einen Musikrechte-Verstoß bei eKiwi-Blog. Das Portal redpoints.io lockt mit echten Videodaten und einer verdächtigen Google-Anmeldung."
---

**⚠️ ACHTUNG, PHISHING: Die hier dokumentierte E-Mail von `claims@redpoints.red` mit dem Betreff „Content usage notice RP-371854D1“ ist ein Phishing-Versuch im Namen von Red Points. Auf dem verlinkten Portal `redpoints[.]io` keine Google-Zugangsdaten eingeben!**

Angeblich verwendet ein Video von **eKiwi-Blog** unlizenzierte Musik von **Epidemic Sound**. Ein vermeintlicher Rechtevertreter verlangt eine Stellungnahme, andernfalls könnten Anwälte folgen. Das Portal kennt sogar das richtige Video samt Vorschaubild. Am Ende wartet eine Google-Anmeldung. Ein erstaunlich aufwendiger Empfang für ein Passwort. 🎣

## Die Mail: Musikrechte mit eingebautem Anwaltsdonner

Am **19. Dezember 2026 um 01:13 Uhr** erscheint als Absender **„Red Points, S.L.“ mit `claims@redpoints.red`**. Die Nachricht behauptet, im Auftrag von „EpidemicSound AB“ zu handeln. Hier der vollständige Nachrichtentext im Original; die Empfängerangabe bleibt ausgespart:

{{< accordion title="Vollständige E-Mail: Content usage notice RP-371854D1" >}}
> Case RP-371854D1 — YouTube / "Die jährliche Tarif-Benachrichtigung der Mobilfunkanbieter – nutzlos?" / Published: 12.12.2026 19:51
>
> Channel reviewed: eKiwi-Blog\
> Platform: YouTube\
> Detection type: audio fingerprint alignment\
> Rights holder: EpidemicSound AB
>
> Our desk — Red Points, S.L. — screens online publications on behalf of EpidemicSound AB. Your channel appeared in that screening because audio in one of your uploads was identified as a close alignment with a protected catalogue recording. No active EpidemicSound plan covering this channel could be located in our records for the upload date of the matched audio.
>
> We ask you to settle this through the case portal rather than by email. Open your case and submit a response together with:
>
> the email address of the account the recording was published from;\
> the plan or licence identifier linked to EpidemicSound AB;\
> short confirmation that this channel existed on that plan on the upload date.
>
> An active plan resolves the entry at once. If you instead consider the detection a mismatch, state your objection in the response and attach any documents supporting it. You may also confirm removal or replacement of the matched audio, or set out another authorisation basis, with papers.
>
> Portal: RP-371854D1 → review case
>
> Please treat the portal as the single point of contact. Replies sent to this mailbox are not read.
>
> A reminder on scope: if the case stays unanswered, EpidemicSound AB may instruct escalation to their legal representatives. That instruction can include a formal demand and further measures to cease unauthorised use and pursue outstanding licence fees.
>
>
> Kind Regards,\
> Rights Operations\
> Red Points, S.L.\
> Authorised representative of EpidemicSound AB\
> Berlín Street 35-42, Barcelona, Spain +34 954 284 413
{{< /accordion >}}

![Die E-Mail](/posts/2026-12-19-redpoints/email.webp)

Die Botschaft: Lizenz nachweisen, Einwand einreichen oder Entfernung bestätigen – aber bitte ausschließlich im Portal. Antworten auf die Mail würden nicht gelesen. Der bequeme Weg zur Klärung ist damit genau der Weg, den der Absender kontrolliert.

**Red Points und Epidemic Sound sind reale Unternehmen; ihre Namen dienen hier als Vertrauenskulisse.** Die Absenderangabe beweist keine Beteiligung der Firmen. Die [offizielle Kontaktseite von Red Points](https://www.redpoints.com/contact/) liegt unter `redpoints.com` und nennt zudem eine andere Hausnummer und Telefonnummer als die Mail. Ein Firmenlogo macht aus einer fremden Domain noch keine Außenstelle.

## Das eigene Video als Kronzeuge

Unter `redpoints[.]io` präsentiert sich ein angebliches Fallportal mit Logo, Navigation, Aktenzeichen und dem passenden Video. Als Befund stehen dort „Fingerprint match“ und „Confidence: High“: angeblich eine Übereinstimmung mit einer Musikaufnahme, mit hoher Sicherheit. Welcher Titel an welcher Stelle erkannt worden sein soll, zeigen die vorliegenden Ausschnitte dagegen nicht. Der Computer ist sich sicher. Die Details hat er offenbar gerade verlegt.

**Fun Fact: Unsere Videos haben gar keine Musik!** 😁

![Angebliches Red-Points-Fallportal auf redpoints.io mit dem eKiwi-Blog-Video, Aktenzeichen RP-371854D1 und behauptetem Musiktreffer.](/posts/2026-12-19-redpoints/page_1.webp)

Auch ein förmliches Schreiben lässt sich im Portal anzeigen. Darin wird eine Antwort bis zum **23. Dezember 2026** verlangt und andernfalls mit gerichtlichen Schritten gedroht. Noch vier Tage bis zum Fest – die Bescherung übernimmt dieses Jahr angeblich die Rechtsabteilung. 🎄

![Im Fallportal eingeblendetes angebliches Schreiben über unlizenzierte Musiknutzung mit einer Antwortfrist bis zum 23. Dezember 2026.](/posts/2026-12-19-redpoints/page_2.webp)

Woher kennt die Seite das Video? Der lange Link enthält einen **Base64-kodierten Datenblock**. Base64 ist eine umkehrbare Textkodierung, keine Verschlüsselung. Der abgebildete dekodierte Inhalt nennt unter anderem Kanalname, Videotitel, Video- und Vorschaubildadresse sowie den angeblichen Rechteinhaber.

![Dekodierter Base64-Datenblock mit Kanalname eKiwi-Blog, Videotitel, YouTube-Adressen und dem behaupteten Rechteinhaber Epidemic Sound AB.](/posts/2026-12-19-redpoints/base64.webp)

**Öffentliche Videodaten reichen also für eine sehr persönliche Kulisse.** Das richtige Vorschaubild belegt weder eine echte Rechteprüfung noch Zugriff auf das YouTube-Konto. Die Seite kennt das Schaufenster, deshalb hat sie noch lange keinen Ladenschlüssel.

## Firefox bekommt plötzlich ein Chrome-Fenster

Für die Stellungnahme erscheint schließlich eine Google-Anmeldung. Auffällig: Außen läuft **Firefox unter Linux**, innen erscheint ein Fenster im **Chrome-/Windows-Look** samt scheinbarer Google-Adresszeile. Ein kleiner Betriebssystemwechsel mitten in der Rechteprüfung. Service muss sein.

![Verdächtige Google-Anmeldung im Chrome-/Windows-Look innerhalb der in Firefox unter Linux geöffneten Seite redpoints.io.](/posts/2026-12-19-redpoints/page_3.webp)

Das spricht stark für **Browser-in-the-Browser-Phishing**: Ein Browserfenster wird innerhalb einer Webseite nachgebaut, einschließlich Adresszeile und Schloss-Symbol. Die angezeigte Adresse `accounts.google.com` kann dann bloß gemalter Text sein. [Kaspersky erklärt diese Täuschungsmethode](https://www.kaspersky.com/blog/browser-in-the-browser-attack/44163/). Der Screenshot liefert dafür deutliche Indizien; Seitenquelltext oder eine technische Aufzeichnung liegen hier nicht vor.

Das naheliegende Ziel sind die **Google-Zugangsdaten und damit möglicherweise der YouTube-Kanal**. Eine erfolgreiche Übernahme ist in diesem Fall nicht dokumentiert.

## Unser Video zum Fall

Hier findet ihr unser Video zum Fall:

{{< youtube "IrHrJCMqkqY" >}}

Außerdem: [Ein weiteres Video zum Thema auf YouTube](https://www.youtube.com/watch?v=ms7i3NuO0oE).

## Was tun? Den Login nicht zur Stellungnahme machen

* **Keine Zugangsdaten, Bestätigungscodes oder Lizenzunterlagen über dieses Portal eingeben beziehungsweise hochladen.** Die Mail als Phishing melden.
* **YouTube Studio unabhängig öffnen** und beim betroffenen Video nach Ansprüchen schauen. [YouTube beschreibt die Prüfung hier](https://support.google.com/youtube/answer/6013276?hl=de). Ein fehlender Eintrag widerlegt nicht jede externe Rechteforderung; klären lässt sich eine solche über selbst recherchierte offizielle Kontaktwege.
* **Schon ein Passwort eingegeben?** Direkt über das echte Google-Konto das Passwort ändern und unbekannte Sitzungen sowie Änderungen an den Sicherheitseinstellungen prüfen. Google bietet eine [Anleitung bei verdächtiger Kontoaktivität](https://support.google.com/accounts/answer/140921?hl=de) und [Hilfe für gehackte YouTube-Kanäle](https://support.google.com/youtube/answer/76187?hl=de).

Zur Prüfung der Google-Logins findet ihr bei uns im eKiwi-Blog die passende Anleitung: [Google-Konto gehackt? Angemeldete Geräte und Zugriffe prüfen](https://ekiwi-blog.de/71906/google-konto-gehackt-angemeldete-geraete-und-zugriffe-pruefen/).

**Fazit:** Echtes Video, geliehene Firmennamen und ein Aktenzeichen ergeben noch keinen echten Rechtsfall. Wer einen Musikvorwurf klären möchte, sollte dafür nicht erst sein Google-Passwort an der Garderobe abgeben.

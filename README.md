# Überraschungspost

Eine Nachricht, die ankommt wie ein kleines Abenteuer: als Flaschenpost am Strand, als
Weihnachtsgruß vom Dach oder als Weihnachtskarte der ganzen Familie – als einzelnes
HTML-Dokument, ohne Server, ohne Tracking, ohne externe Abhängigkeiten.

**Live:** https://www.btm404.de/Ueberraschungspost/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Flaschenpost** | Karibik bei Sonne oder Mondschein: Eine Flasche treibt an den Strand, das Siegel bricht, das Pergament rollt sich auf und die Schrift erscheint wie von Hand geschrieben. |
| **Weihnachtsgruß** | Acht Rentiere und ein Schlitten landen auf einem verschneiten Dach, der Weihnachtsmann wirft einen Umschlag mit dem Namen des Empfängers. |
| **Familien-Weihnachtskarte** | Bis zu 60 Empfänger auf einmal, jeder mit eigenem Link und eigener Anrede; Textvorschläge und eine gedruckte Klappkarte (ein Blatt A4) mit Foto und QR-Code. |
| **Siegel und Beigaben** | Vier Siegel (Herz, Anker, Kompass, Initialen); in der Flasche Muschel, Sand, Rosen, Schlüssel oder Piratenschiff, im Umschlag Tannenzweig, Kugel, Zuckerstange, Strohstern oder Lebkuchen. |
| **Fotokarte** | Aus einem eigenen Foto malt die Seite auf dem Gerät eine Karte (1440 × 1800 Pixel) mit Sofortbild vor Dorf oder Strand. Sie geht mit dem Link darunter als eine Nachricht in den Chat. |
| **Kurze Links** | Der Brief wird mit einem eigenen Verfahren verdichtet: im Mittel rund 100 Zeichen, ohne fremden Kurzlink-Dienst. |
| **Musik** | Beim Weihnachtsgruß klingt zum Anflug eine Melodie mit Schlittenschellen, beim Lesen leise eine Spieluhr. Die Note oben rechts schaltet sie aus. |
| **Rätselschloss** | Die Post öffnet sich nur mit der richtigen Antwort. Die Nachricht ist damit wirklich verschlüsselt (AES-256), die Antwort steht nicht im Link. |
| **Erst ab einem Datum** | Vorher zeigt die Karte Datum, Restzeit und den Grund fürs Warten. |
| **Geheimtinte** | Eine zweite Zeile, die erst beim Reiben mit dem Finger sichtbar wird. |
| **Zurückwerfen** | Der Empfänger schreibt direkt zurück; Namen und Szene sind schon eingetragen. |
| **Drucken** | Pergament oder Weihnachtsbrief auf A4, bei der Familienkarte alle Klappkarten in einem Rutsch. |
| **Erst selbst ansehen** | Zeigt alles so, wie es der Empfänger sieht. |
| **Chef kommt!** | Ein Druck auf den roten Knopf zeigt sofort eine Tabelle; Esc oder „Zurück“ führt wieder an den Strand. |

---

## Bedienung

Oben die Art wählen, Namen und Nachricht eintragen, Siegel und Beigabe aussuchen, auf
Wunsch verschließen, Link erstellen und selbst verschicken. Der Empfänger tippt die
Flasche oder das Siegel an.
Die ganze Nachricht steht im Link hinter „#“; dieser Teil wird nicht an einen Server
übertragen. Der Link läuft nicht ab, lässt sich aber auch nicht zurückholen. Ein Foto
steht nicht im Link: „Foto mit Link verschicken“ gibt die fertige Karte an die Teilen-Funktion des
Geräts. In Safari und am iPhone wird der Link dabei kopiert und im Chat unter dem Bild eingesetzt.
Ohne Teilen-Funktion wird die Karte gespeichert.
Alles läuft ausschließlich im Browser; es wird nichts gespeichert und nichts übertragen.

---

## Annahmen & Grenzen

- Ohne Rätselschloss kann jeder die Nachricht lesen, der den Link hat, mit Fachwissen auch vor dem Datum.
- Mit Rätselschloss bleiben Namen, Frage, Hinweis, Datum und Grund lesbar. Verfahren: AES-256-GCM, Schlüssel aus der Antwort per PBKDF2 (SHA-256, 600.000 Runden). Kurze Wörter lassen sich trotzdem mit viel Rechenzeit erraten.
- Antworten werden großzügig verglichen: Groß- und Kleinschreibung, Satzzeichen, Leerzeichen und „und“ spielen keine Rolle, Umlaute gelten auch als „ae“, „oe“, „ue“.
- Das Datum richtet sich nach der Uhr des Geräts.
- Eine Nachricht hat höchstens 900 Zeichen, die Geheimtinte 120.
- Safari gibt Bild und Text nicht verlässlich zusammen weiter; deshalb dort der Weg über die Zwischenablage. Das Rätselschloss schützt das Foto nicht.
- Links vom 24.12.2026 mit eingebettetem kleinem Foto bleiben lesbar.
- Sehr lange Links können manche Dienste abschneiden; die Seite erkennt das an einer Prüfsumme und meldet es.
- Der Link steht im Browserverlauf und beim Dienst, über den er verschickt wird.
- Reisezeit und Strecke sind erfunden und ergeben sich aus dem Brief; im Link stehen sie nicht. Die Namen der Rentiere stammen aus dem Gedicht „A Visit from St. Nicholas“ von 1823.
- Kann das Gerät die Karibik nicht berechnen, erscheint die Flasche als Bild; bei reduzierter Bewegung stehen alle Szenen still.
- Viele Handys geben Ton erst frei, wenn man den Bildschirm einmal berührt hat; bis dahin läuft der Anflug still. Lautlos gestellte Geräte bleiben still.
- Zufall für Schnee und Schellen: `crypto.getRandomValues`.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks. Dazu `weihnachten.html`: eine kleine Weiterleitung, damit Weihnachtslinks im Messenger ein eigenes Vorschaubild haben.
- Das Meer berechnet der Grafikchip Bild für Bild (WebGL 2, selbst geschriebene Shader), bis zur Auflösung 4K. Himmel, Wolken und Sand sind dafür in 3840 Pixeln Breite vorab berechnet; Palme, Flasche, Pergament, Siegel, Beigaben, Dorf und Gespann sind eigene 3D-Bilder.
- Die Musik wird im Browser aus einzelnen Schwingungen errechnet (Web Audio API), ohne Tonaufnahme.
- Kurze Adressen: `btm404.de/w` (Weihnachten) und `btm404.de/f` (Flaschenpost) leiten nur auf diese Seite weiter. Links in den älteren, längeren Formaten bleiben lesbar.
- Textverdichtung mit gemischten Zusammenhangsmodellen und einem eigenen deutschen Wortschatz, selbst geschrieben.
- Verschlüsselung mit der Web Crypto API des Browsers; QR-Codes nach ISO/IEC 18004 im Browser erzeugt.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- `index.html` ist minifiziert.

---

## Bilder Dritter

Mond: berechnet aus der Mondkarte des Lunar Reconnaissance Orbiter (NASA’s Scientific
Visualization Studio, CGI Moon Kit). Die NASA steht in keiner Verbindung zu dieser Seite.

---

## Musik

„Jingle Bells“ (James Lord Pierpont, 1857; Refrain in der spätestens 1898 verbreiteten
Fassung) und „Stille Nacht“ (Franz Xaver Gruber, 1818), beide gemeinfrei, in eigenem Satz.

---

## Schriften

Charm – © 2018 The Charm Project Authors, SIL Open Font License 1.1.
Pinyon Script – © 2022 The PinyonScript Project Authors, SIL Open Font License 1.1.
Cinzel – © 2020 The Cinzel Project Authors, SIL Open Font License 1.1.
Cormorant Garamond – © 2015 The Cormorant Project Authors, SIL Open Font License 1.1.
Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten – auch an Logo, Favicon, Grafiken, Texten und Gestaltung sowie an den Zeichen „btm404“ und „tangomike“; jede Verwendung, auch auszugsweise oder zum Training von Software, nur mit schriftlicher Genehmigung. Siehe [LICENSE](LICENSE).
Privates, nicht kommerzielles Angebot. Kontakt, Lob und Tadel: operator@btm404.de
[Übersicht & Datenschutz](https://www.btm404.de/)

# OCMate – IPTV-App für Android TV, Google TV und Fire TV

Dieses Projekt erzeugt die installierbare App **OCMate.apk**. Du brauchst dafür kein Android Studio. GitHub baut die App kostenlos für dich.

## 1. App bauen lassen (einmalig, am PC oder Handy-Browser)

1. Auf **github.com** anmelden oder kostenlos registrieren.
2. Oben rechts **+ → New repository**:
   - Name: `ocmate`
   - Sichtbarkeit: **Public** (nötig, damit der Fernseher die APK ohne Login herunterladen kann; deine Zugangsdaten landen nie im Projekt)
   - **Create repository**
3. Im neuen Repo auf **uploading an existing file** klicken und den **Inhalt** dieses Ordners hineinziehen (alle Dateien und Ordner, auch `.github`). Danach **Commit changes**.
   - Tipp: Am PC den entpackten Ordner öffnen, alles markieren (Strg+A) und ins Browserfenster ziehen. Versteckte Ordner wie `.github` vorher sichtbar machen.
4. Oben auf **Actions** klicken. Der Lauf „OCMate APK bauen“ startet automatisch und dauert etwa 3–5 Minuten. Grüner Haken = fertig.
5. Rechts unter **Releases** liegt jetzt **OCMate.apk**.

Dein Download-Link lautet dann:

```
https://github.com/DEIN-NAME/ocmate/releases/latest/download/OCMate.apk
```

## 2. Auf dem Fernseher installieren

1. **Downloader** erlauben, Apps zu installieren:
   - **Google TV / Android TV:** Einstellungen → Apps → Sicherheit und Einschränkungen → Unbekannte Quellen → Downloader einschalten
   - **Fire TV:** Einstellungen → Mein Fire TV → Entwickleroptionen → Apps unbekannter Herkunft → Downloader einschalten
2. In Downloader den Link von oben eingeben (mit `https://` vorne).
   - Der Link ist lang. Kürzer geht es mit einem Kurzlink-Dienst (z. B. is.gd) am Handy.
3. **Installieren** → **Öffnen**. OCMate erscheint danach auf dem Startbildschirm.

## 3. Einrichten

In OCMate auf **Einstellungen → Playlist hinzufügen**:

- **Xtream Codes:** Server, Benutzername, Passwort.
- **M3U-Link:** die Playlist-Adresse deines Anbieters.

## Fernbedienung

| Taste | Funktion |
|---|---|
| Pfeiltasten | Bewegen |
| OK | Auswählen / Abspielen |
| Kanal + / − | Umschalten |
| Ziffern | Kanalnummer direkt |
| Zurück | Schließen, zurück zu Live TV, zuletzt App beenden |
| Guide-Taste | TV-Guide |
| Im Vollbild: OK | Senderliste einblenden |
| Im Vollbild: → oder Menü ☰ | Optionen (Bildformat, Tonspur, Untertitel, Sleep-Timer, externer Player) |
| Im Film: ↑ | Optionen (auch Tempo) |

## Updates

Neue Version von `app/src/main/assets/ocmate.html` hochladen → GitHub baut automatisch neu. Auf dem Fernseher denselben Link in Downloader erneut öffnen und über die alte App installieren. Favoriten und Playlists bleiben erhalten.

## Grenzen

- Aufnahmen auf Speicher gibt es noch nicht. Catch-up funktioniert, wenn dein Anbieter Archive hat.
- iPhone: der eingebaute Player spielt nur HLS-Streams (m3u8) und MP4-Filme. MKV-Filme lassen sich über „In VLC öffnen“ an die kostenlose VLC-App übergeben.
- Erinnerungen und Sleep-Timer arbeiten nur, solange OCMate geöffnet ist.

## Technik

- Kotlin, WebView-Oberfläche, Android 5.0+ (minSdk 21), Leanback-Starter für TV
- Wiedergabe über ExoPlayer (Media3): Hardware-Decoder für 4K/HEVC und Dolby, MPEG-TS und HLS, Filme in MKV/MP4
- Netzwerk-Anfragen laufen über die App selbst. Dadurch funktionieren http-Streams und Server, die Browser blockieren (CORS).
- Der Signaturschlüssel `app/ocmate.keystore` liegt bewusst im Projekt, damit jede neue Version sich über die alte installieren lässt. Für eine Veröffentlichung im Play Store bräuchte es einen eigenen, geheimen Schlüssel.

## Samsung-Fernseher

Samsung-Fernseher (Tizen) können keine APK installieren. Die Samsung-Version liegt im Ordner `samsung/`.

- Einfach (ohne Tizen Studio): `samsung/ANLEITUNG-APPS2SAMSUNG.md` – Paket: https://github.com/oender1973-cmd/ocmate/releases/latest/download/OCMate.wgt
- Mit Tizen Studio: `samsung/ANLEITUNG.md`

## iPhone

Die iPhone-Version liegt im Ordner `ios/` (Swift, gleiche Oberfläche). GitHub baut daraus automatisch `OCMate.ipa`: https://github.com/oender1973-cmd/ocmate/releases/latest/download/OCMate.ipa – Installation mit Sideloadly, Anleitung in `ios/ANLEITUNG.md`.

## Neu in 2.0

- **Länder:** Einstellungen → Länder. Ein Klick blendet alle Gruppen eines Landes aus (z. B. TR, FR, NL).
- **Lieblingsgruppen:** Stern in Einstellungen → Gruppen oder Menü-Taste ☰ auf einer Gruppe. Diese stehen in der Live-Liste oben.
- **Mit Handy einrichten (Fire TV / Android TV):** Einstellungen → Playlist hinzufügen → „Mit Handy einrichten (QR-Code)“. QR-Code scannen, Zugangsdaten am Handy eintippen, senden. Funktioniert nur im selben WLAN, ohne fremden Server.

## Neu in 3.0

- **Echter Player (Fire TV / Android):** ExoPlayer statt Browser-Video. Unter Einstellungen → Player lässt sich auf den Web-Player zurückschalten.
- **Filme und Serien** (Xtream): eigene Bereiche mit Kategorien, „Weiterschauen“, Spulen und automatischer nächster Folge.
- **EPG:** wird im Hintergrund verarbeitet und zwischengespeichert (12 Stunden). Der Start blockiert nicht mehr.
- **Sicherung:** Quellen, Favoriten und Einstellungen als Datei sichern und einspielen (Fire TV: über „Mit Handy einrichten“).
- **Kindersicherung:** PIN wird nicht mehr im Klartext gespeichert, Sperre nach 5 Fehlversuchen, Löschen und Zurücksetzen nur mit PIN.

## Neu in 3.1

- **Senderliste im Vollbild:** OK blendet links die Senderliste ein, ohne das Bild zu verlassen.
- **Optionen im laufenden Bild:** Bildformat (Original, Zoom, Strecken), Tonspur, Untertitel, Sleep-Timer, bei Filmen das Tempo.
- **Erinnerungen:** kommende Sendung im Programm öffnen → „Erinnern“. OCMate meldet sich eine Minute vorher.
- **Start mit letztem Sender:** Einstellungen → Allgemein.
- **Merkliste** für Filme und Serien (Menü-Taste ☰ auf dem Titel oder „Merken“ im Fenster), **Suche über die ganze Bibliothek** statt nur in einer Kategorie.
- **Externer Player:** Sender oder Film an VLC, MX Player o. Ä. übergeben (Android/Fire TV: Auswahl des Systems; iPhone: VLC).
- **Kleinigkeiten:** Kanäle A–Z sortieren, EPG-Intervall wählbar, Auflösung (4K/1080p) in der Einblendung, AirPlay auf dem iPhone.

## Neu in 3.2

- **Player gibt nicht mehr so schnell auf:** Bricht ein laufender Sender ab oder bleibt das Bild stehen, verbindet OCMate bis zu dreimal neu. Kommt 25 Sekunden lang keine Antwort, erscheint eine Meldung statt ewigem Warten.
- **Ausweich-Player:** Kann der Geräte-Player (Fire TV / Android) einen Sender nicht abspielen, versucht OCMate automatisch den Web-Player.
- **4K:** Fällt der bevorzugte Decoder des Geräts aus, wird der nächste passende genommen.
- **HLS ohne .m3u8:** Adressen ohne Endung, die eine HLS-Liste liefern, werden erkannt.
- **Stream-Info:** Optionen zeigen Codec, Auflösung, Ton, Decoder und ausgelassene Bilder – hilfreich bei Fehlermeldungen.

## Neu in 3.3

- **Abo-Hinweise (Xtream):** OCMate meldet, wenn das Abo abgelaufen ist, in den nächsten 7 Tagen abläuft oder alle Verbindungen belegt sind. Unter Einstellungen → Quellen stehen Testzugang und belegte Verbindungen.
- **Qualitätskennzeichen:** Sender mit 4K, FHD oder HEVC im Namen tragen ein Kennzeichen in der Senderliste.

## Neu in 3.4

- **Kostenlose Sender ohne Abo:** Einstellungen → Quelle hinzufügen → „Kostenlose Sender", Länder wählen, fertig. Die Listen kommen aus dem offenen Verzeichnis [iptv-org](https://github.com/iptv-org/iptv) (frei empfangbare Streams). Gruppen tragen das Länderkürzel, Länderfilter und Lieblingsgruppen funktionieren wie gewohnt. Nicht jeder Sender läuft immer; eine Programmvorschau gibt es nur mit eigenem EPG-Link.

## Neu in 3.5

- **iPhone spielt jetzt auch MPEG-TS** (ab iOS 17.1): Viele Anbieter liefern Sender nur als TS. Die App reicht Streams dafür jetzt fortlaufend durch und nutzt eine neuere Wiedergabe-Bibliothek (mpegts.js 1.8.2).
- **Erlaubte Formate des Anbieters:** OCMate liest aus den Kontodaten, ob der Anbieter HLS und/oder TS erlaubt, und versucht nur passende Formate. Steht unter Einstellungen → Quellen.
- **Verständlichere Fehlermeldung** auf dem iPhone, mit der tatsächlichen Antwort des Servers (HTTP-Status).

## Neu in 3.6

- **iPhone wieder wie 3.0:** Sender starten zuerst über den Apple-Player (HLS), die AirPlay-Umstellung aus 3.1 ist zurückgenommen. MPEG-TS wird nur noch als zweiter Versuch genutzt.
- Playlists, EPG und API laufen auf dem iPhone wieder über den bewährten Abruf; nur Live-TS wird stückweise durchgereicht.

## Neu in 3.7

- **Farbschemata:** Einstellungen → Allgemein → Farbschema (Standard, Tiefschwarz, Mitternachtsblau, Smaragd, Koralle).
- **Einzelne Sender ausblenden:** Optionen im laufenden Bild → „Sender ausblenden"; rückgängig unter Einstellungen → Allgemein.
- **Geschwindigkeitstest:** Einstellungen → Allgemein, zeigt Mbit/s und ob es für HD oder 4K reicht.
- **Film- und Seriendetails:** Besetzung, Regie und Genre aus den Angaben des Anbieters.

## Neu in 3.8

- **Favoriten umsortieren:** Optionen im laufenden Bild → „Favorit nach oben / nach unten".
- **Filme und Serien sortieren:** Reihenfolge des Anbieters, Neu hinzugefügt, A–Z oder Beste Bewertung (Auswahl oben rechts in der Film-/Serienansicht).

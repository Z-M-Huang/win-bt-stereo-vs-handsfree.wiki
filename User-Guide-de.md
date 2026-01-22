# Benutzerhandbuch

Willkommen beim Benutzerhandbuch des Bluetooth Audio Mode Managers. Diese Anleitung hilft Ihnen beim Herunterladen, Installieren und Verwenden der Anwendung.

**Andere Sprachen:** [English](User-Guide) | [简体中文](User-Guide-zh-CN) | [繁體中文](User-Guide-zh-TW) | [Español](User-Guide-es) | [Français](User-Guide-fr) | [日本語](User-Guide-ja)

---

## Inhaltsverzeichnis

1. [Was macht diese App?](#was-macht-diese-app)
2. [Download und Installation](#download-und-installation)
3. [Erster Start](#erster-start)
4. [Symbol sichtbar halten](#symbol-sichtbar-halten)
5. [Die Symbole verstehen](#die-symbole-verstehen)
6. [Das Menü verwenden](#das-menü-verwenden)
7. [Einstellungen](#einstellungen)
8. [Häufig gestellte Fragen](#häufig-gestellte-fragen)
9. [Fehlerbehebung](#fehlerbehebung)

---

## Was macht diese App?

### Das Problem

Wenn Sie Bluetooth-Kopfhörer mit Windows verwenden, bemerken Sie möglicherweise, dass die Audioqualität plötzlich schlechter wird, wenn Sie:
- Einem Videoanruf beitreten (Zoom, Teams, Discord, etc.)
- Voice-Chat in Spielen verwenden
- Audio mit einer Anwendung aufnehmen
- Eine Anwendung verwenden, die das Mikrofon aktiviert

Dies geschieht, weil Bluetooth-Kopfhörer zwei Modi haben:
- **Stereo-Modus (A2DP)**: Hochwertige Audioqualität zum Musikhören und für Videos
- **Freisprechmodus (HFP)**: Niedrigere Audioqualität, die Mikrofonnutzung ermöglicht

Windows wechselt automatisch in den Freisprechmodus, sobald eine Anwendung versucht, Ihr Mikrofon zu verwenden, auch wenn Sie das nicht möchten.

### Die Lösung

Diese App hilft Ihnen:
- **Zu sehen**, in welchem Modus sich Ihre Kopfhörer befinden
- **Zu wissen**, wann der Modus wechselt
- **Zu identifizieren**, welche App den Wechsel verursacht hat
- **Zu erzwingen**, dass Ihre Kopfhörer im hochwertigen Stereo-Modus bleiben

---

## Download und Installation

### Schritt 1: Download

1. Gehen Sie zur [**Releases-Seite**](https://github.com/Z-M-Huang/win-bt-stereo-vs-handsfree/releases)
2. Finden Sie die neueste Version (oben)
3. Klicken Sie auf die `.zip`-Datei zum Herunterladen (z.B. `win-bt-stereo-vs-handsfree-v0.3.0-windows-x64.zip`)

### Schritt 2: Entpacken

1. Finden Sie die heruntergeladene `.zip`-Datei (normalerweise im Downloads-Ordner)
2. Klicken Sie mit der rechten Maustaste auf die Datei und wählen Sie **"Alle extrahieren..."**
3. Wählen Sie, wo Sie die App speichern möchten (z.B. `C:\Programme\BluetoothAudioManager`)
4. Klicken Sie auf **"Extrahieren"**

### Schritt 3: Dateien überprüfen

Nach dem Entpacken sollten Sie haben:
```
win_bt_stereo_vs_handsfree.exe    (die Hauptanwendung)
resources/                         (Ordner mit Symbolen)
  ├── app.ico
  ├── tray_stereo.ico
  ├── tray_handsfree.ico
  └── tray_unknown.ico
```

**Wichtig:** Behalten Sie den `resources`-Ordner am selben Ort wie die `.exe`-Datei.

---

## Erster Start

### Die App starten

1. Doppelklicken Sie auf `win_bt_stereo_vs_handsfree.exe`
2. Die App startet und erscheint in Ihrem **Systemtray** (der Bereich mit kleinen Symbolen neben der Uhr, unten rechts auf Ihrem Bildschirm)

### Die App finden

Die App läuft im **Systemtray** (auch Infobereich genannt). Suchen Sie nach dem kleinen Symbol neben Ihrer Uhr:

- Wenn Sie das Symbol nicht sehen, klicken Sie auf **^** (Pfeil nach oben) im Systemtray, um versteckte Symbole anzuzeigen
- Das Symbol ändert sich je nach aktuellem Audiomodus

---

## Symbol sichtbar halten

Standardmäßig versteckt Windows die meisten Tray-Symbole. Wir empfehlen, das Symbol dieser App immer sichtbar zu machen, damit Sie schnell Ihren Audiomodus sehen können.

### Windows 11

1. **Klicken Sie mit der rechten Maustaste** auf einen leeren Bereich Ihrer Taskleiste
2. Klicken Sie auf **"Taskleisteneinstellungen"**
3. Scrollen Sie nach unten und klicken Sie auf **"Andere Taskleistensymbole"**, um es zu erweitern
4. Finden Sie **"Bluetooth Audio Mode Manager"** in der Liste
5. Schalten Sie den Schalter auf **EIN**

### Windows 10

1. **Klicken Sie mit der rechten Maustaste** auf einen leeren Bereich Ihrer Taskleiste
2. Klicken Sie auf **"Taskleisteneinstellungen"**
3. Scrollen Sie nach unten und klicken Sie auf **"Symbole für die Anzeige auf der Taskleiste auswählen"**
4. Finden Sie **"Bluetooth Audio Mode Manager"** in der Liste
5. Schalten Sie den Schalter auf **EIN**

Jetzt wird das Symbol immer in Ihrer Taskleiste sichtbar sein!

---

## Die Symbole verstehen

Das Tray-Symbol ändert sich basierend auf Ihrem Bluetooth-Audiomodus:

| Symbol | Modus | Bedeutung |
|--------|-------|-----------|
| 🎵 (Musiknote) | **Stereo** | Hochwertiger Audiomodus. Am besten für Musik, Videos und Spiele. |
| 🎤 (Headset) | **Freisprechen** | Niedrigerer Audiomodus. Mikrofon ist aktiv. |
| ❓ (Fragezeichen) | **Unbekannt** | Kein Bluetooth-Audiogerät erkannt oder die App kann den Modus nicht bestimmen. |

---

## Das Menü verwenden

Klicken Sie mit der rechten Maustaste auf das Tray-Symbol, um das Menü zu öffnen.

### Menüoptionen

#### Modusanzeige
Oben sehen Sie den aktuellen Modus: **"Modus: Stereo"** oder **"Modus: Freisprechen"**

#### Geräteoptionen
Für jedes Bluetooth-Audiogerät sehen Sie ein Untermenü mit:

- **Stereo erzwingen**: Deaktiviert den Freisprechdienst auf diesem Gerät. Ihre Kopfhörer bleiben im Stereo-Modus, aber Sie können das Mikrofon nicht verwenden.
- **Freisprechen erlauben**: Aktiviert den Freisprechdienst wieder. Ihre Kopfhörer können wieder in den Freisprechmodus wechseln.
- **Neu verbinden**: Trennt und verbindet das Bluetooth-Gerät neu. Nützlich, wenn das Audio Probleme hat.

#### Apps, die HFP verwenden
Im Freisprechmodus zeigt dies, welche Apps das Mikrofon verwenden und den Moduswechsel verursachen.

#### Weitere Optionen
- **Einstellungen**: Einstellungsfenster öffnen
- **Nach Updates suchen**: Prüfen, ob eine neue Version verfügbar ist
- **Über**: App-Informationen und Credits anzeigen
- **Beenden**: Anwendung schließen

---

## Einstellungen

Klicken Sie im Menü auf **"Einstellungen"**, um das Einstellungsfenster zu öffnen.

### Sprache
Wählen Sie Ihre bevorzugte Sprache für die App-Oberfläche. Wählen Sie **"Systemstandard"**, um automatisch Ihre Windows-Sprache zu verwenden.

### Mit Windows starten
Wenn aktiviert, startet die App automatisch, wenn Sie sich bei Windows anmelden.

### Benachrichtigungen anzeigen für:
- **Audiomodus-Änderungen**: Benachrichtigung erhalten, wenn Ihre Kopfhörer zwischen Stereo- und Freisprechmodus wechseln
- **Mikrofonnutzung**: Benachrichtigung erhalten, wenn eine App das Mikrofon startet oder beendet
- **Fehler und Warnungen**: Benachrichtigungen über Probleme oder wichtige Nachrichten erhalten

### Automatisch nach Updates suchen
Wenn aktiviert, prüft die App regelmäßig auf neue Versionen und benachrichtigt Sie, wenn ein Update verfügbar ist.

---

## Häufig gestellte Fragen

### F: Brauche ich Administratorrechte?
**A:** Nein. Die App funktioniert ohne Administratorrechte für den normalen Betrieb.

### F: Wird diese App viel Akku verbrauchen?
**A:** Nein. Die App ist sehr ressourcenschonend und verwendet minimale Systemressourcen.

### F: Kann ich mein Mikrofon mit aktiviertem "Stereo erzwingen" verwenden?
**A:** Nein. Wenn Sie "Stereo erzwingen", wird der Freisprechdienst deaktiviert, was bedeutet, dass das Bluetooth-Mikrofon nicht funktioniert. Wenn Sie das Mikrofon verwenden müssen, klicken Sie zuerst auf "Freisprechen erlauben".

### F: Warum sinkt meine Audioqualität während Anrufen?
**A:** Dies ist normales Bluetooth-Verhalten. Wenn eine App das Mikrofon verwendet, wechselt Windows in den Freisprechmodus mit niedrigerer Audioqualität. Dies ist eine Einschränkung der Bluetooth-Technologie, kein Fehler.

### F: Die App erkennt meine Bluetooth-Kopfhörer nicht
**A:** Stellen Sie sicher, dass:
1. Ihre Kopfhörer über Bluetooth verbunden sind (nicht USB)
2. Audio über das Bluetooth-Gerät wiedergegeben wird
3. Das Gerät in den Windows-Soundeinstellungen erscheint

### F: Kann diese App meine Bluetooth-Audioqualität verbessern?
**A:** Die App kann die Audioqualität nicht über das hinaus verbessern, was der Stereo-Modus (A2DP) bietet. Sie hilft Ihnen, im Stereo-Modus zu bleiben und den niedrigeren Freisprechmodus zu vermeiden, wenn Sie das Mikrofon nicht benötigen.

---

## Fehlerbehebung

### Das Symbol erscheint nicht im Systemtray
1. Prüfen Sie, ob die App läuft (schauen Sie im Task-Manager)
2. Klicken Sie auf den **^**-Pfeil im Systemtray, um versteckte Symbole zu sehen
3. Folgen Sie den Schritten in [Symbol sichtbar halten](#symbol-sichtbar-halten), um es immer sichtbar zu machen

### Die App zeigt "Unbekannt"-Modus
- Stellen Sie sicher, dass Ihr Bluetooth-Audiogerät verbunden ist
- Spielen Sie etwas Audio über das Gerät ab
- Warten Sie einige Sekunden, bis die App den Modus erkennt

### Stereo erzwingen funktioniert nicht
- Das Gerät muss möglicherweise nach dem Ändern dieser Einstellung neu verbunden werden
- Versuchen Sie die Option "Neu verbinden" im Gerätemenü
- Einige Geräte unterstützen das Deaktivieren von HFP möglicherweise nicht

### Benachrichtigungen erscheinen nicht
1. Prüfen Sie die Windows-Benachrichtigungseinstellungen
2. Stellen Sie sicher, dass "Fokusunterstützung" / "Nicht stören" ausgeschaltet ist
3. Überprüfen Sie, ob die Benachrichtigungseinstellungen in den App-Einstellungen aktiviert sind

### Die App stürzt ab oder startet nicht
1. Stellen Sie sicher, dass sich der `resources`-Ordner am selben Ort wie die `.exe`-Datei befindet
2. Versuchen Sie, die App als Administrator auszuführen (Rechtsklick → Als Administrator ausführen)
3. Prüfen Sie, ob Ihr Antivirenprogramm die App blockiert

---

## Brauchen Sie weitere Hilfe?

Wenn Sie Fragen oder Probleme haben, die hier nicht behandelt werden:

1. Schauen Sie auf der [GitHub Issues](https://github.com/Z-M-Huang/win-bt-stereo-vs-handsfree/issues)-Seite nach ähnlichen Problemen
2. Erstellen Sie ein neues Issue, wenn Ihr Problem noch nicht gemeldet wurde

---

*Diese Dokumentation ist für Bluetooth Audio Mode Manager v0.3.0 und später.*

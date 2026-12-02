# AxisVM Smart Modeler

Der AxisVM Smart Modeler erzeugt aus Bauplänen (PDF) ein AxisVM-Modell. Er läuft als eigene App neben AxisVM und
verbindet sich von selbst mit der offenen AxisVM. Es gibt zwei Wege:

- **Mit KI:** Die KI liest die Pläne und macht einen Entwurf des Modells. Der Ingenieur prüft ihn im Gespräch mit
  ihr und korrigiert, bevor das Modell geschrieben wird. Die KI braucht ein Plansatzpaket.
- **Selbst zeichnen:** Der Ingenieur zeichnet das Modell selbst auf dem Plan, ohne KI.

Oben rechts in der App wechselt der Umschalter „Mit KI | Selbst zeichnen“ zwischen beiden. Beide arbeiten am selben
Entwurf.

Ein geschriebenes Modell lässt sich später nachführen: Die App ändert nur, was sich seit dem letzten Export geändert
hat, und lässt Änderungen von Hand in AxisVM stehen.

Die App gibt es auf Deutsch, Französisch, Italienisch und Englisch.

## Herunterladen

Die neueste Version liegt unter [Releases](../../releases/latest):
`AxisVMSmartModeler_Setup_<Version>.exe`. Bis Version 1.0.4.0 hiess die App „AxisVM Modellgenerator“ und das
Setup `AxisVMModellgenerator_Setup_<Version>.exe`.

## Voraussetzungen

- Windows 10 oder 11, 64 Bit
- AxisVM 27 oder AxisVM X8
- Administratorrechte für das Setup
- Internetverbindung: Projekte, Pläne und die KI laufen über den Server `ki.loca-software.com`
- Eine Lizenz für den AxisVM Smart Modeler; für „Mit KI“ zusätzlich ein Plansatzpaket

## Installieren

1. AxisVM schliessen.
2. Das Setup ausführen. Es installiert die App nach `C:\Program Files\AxisVM Smart Modeler` und legt Verknüpfungen
   im Startmenü und auf dem Desktop an. Für AxisVM X8 legt es zusätzlich das Plugin nach
   `<AxisVM>\Plugins\SmartModeler`; AxisVM 27 braucht kein Plugin.
3. AxisVM starten, dann den AxisVM Smart Modeler über das Startmenü oder den Desktop. Die App verbindet sich von selbst
   mit der laufenden AxisVM.

War AxisVM während der Installation offen, AxisVM einmal neu starten.

## Aktualisieren

Die App prüft bei jedem Start, ob es hier eine neuere Version gibt, und bietet sie an. Mit „Jetzt aktualisieren“
lädt sie das Setup, prüft seine Signatur und installiert es über die bisherige Version. Einstellungen und Projekte
bleiben erhalten.

- AxisVM vorher schliessen. Läuft AxisVM X8, wird die App ersetzt, das Plugin aber erst beim nächsten Setup.
- Die App startet nur ein Setup mit gültiger Signatur. Neben jedem Setup liegt dafür eine Datei `.sig`.

Wer lieber von Hand aktualisiert, lädt das neueste Setup hier herunter und führt es aus.

### Umstieg vom AxisVM Modellgenerator (1.0.x)

Die Versionen bis 1.0.4.0 finden das neue Setup nicht von selbst, weil es einen neuen Namen trägt. Das neueste
Setup einmal hier herunterladen und ausführen. Es entfernt den bisherigen Modellgenerator samt Verknüpfungen und
Plugin und installiert den AxisVM Smart Modeler. Beim ersten Start übernimmt die App Lizenz, Einstellungen und
Projekte. Ausnahmen in Firewall oder Virenschutz für `AxisVMModellgenerator.exe` auf
`C:\Program Files\AxisVM Smart Modeler\AxisVMSmartModeler.exe` umstellen.

## Daten

Projekte und Pläne liegen auf dem Server `ki.loca-software.com` in Deutschland, auch wenn der Ingenieur selbst
zeichnet. Mit KI gehen Planinhalte, Chat und Ergebnisse der Werkzeuge zusätzlich an Anthropic. Fehler und
Abstürze meldet die App mit ihren Protokollen automatisch; „Hilfe › Problem melden…“ schickt einen eigenen Bericht.
Die Einzelheiten regeln die AGB und der Datenschutzhinweis von Ingware.

## Kontakt

Fragen, Lizenzen und Fehler: Ingware AG

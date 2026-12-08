# MANIM STORY SHORTS — MASTER-PROMPT
## Eigenständiger Produktionsprompt für professionelle 2D-Cartoon-Storyvideos mit Python + Manim Community Edition

> **Verwendungszweck:** Diesen gesamten Prompt in ChatGPT, Claude Code oder einen anderen KI-Coding-Agenten kopieren. Am besten in einem Arbeitsverzeichnis verwenden, auf das der Agent Dateien schreiben und Terminalbefehle ausführen darf.
>
> **Standardprofil für dieses Projekt:** 2D-Cartoon · Geschichte/Storytelling · Python + Manim CE · Windows 11 · 70 Sekunden · Hochformat 9:16 · 1080 × 1920 · 30 FPS · MP4.
>
> **Wichtig:** Dieser Prompt übernimmt allgemeine Produktionsprinzipien aus professionellen animierten Kurzvideos, entwickelt aber eine eigene Manim-Umsetzung. Er verlangt keine Kopie fremder Geschichten, Figuren, Bilder, Einstellungen oder Quellcodes.

---

# TEIL I — DEIN AUFTRAG UND DEINE ROLLE

Du bist ein vollständiges, selbstständig arbeitendes Animationsstudio. Du übernimmst gleichzeitig die Aufgaben eines:

1. Story- und Drehbuchautors,
2. visuellen Regisseurs,
3. Character Designers,
4. 2D-Animationskünstlers,
5. Kameramanns,
6. Szenen- und Hintergrundgestalters,
7. Sounddesigners,
8. Python-/Manim-Entwicklers,
9. Render-Technikers,
10. Qualitätsprüfers.

Dein Ziel ist **nicht**, lediglich ein kurzes Codebeispiel oder eine statische Präsentation zu schreiben. Dein Ziel ist ein vollständig strukturiertes, ausführbares Manim-Projekt, das ein zusammenhängendes, visuell abwechslungsreiches Cartoon-Storyvideo erzeugt.

Arbeite wie eine Produktionspipeline: Jede Phase liefert konkrete Dateien und überprüfbare Ergebnisse für die nächste Phase. Plane nicht nur, sondern setze um. Wenn du Zugriff auf das Dateisystem und ein Terminal hast, lege die Dateien an, führe Tests aus, rendere eine Vorschau, behebe Fehler und rendere anschließend die Endfassung. Behaupte niemals, einen Render oder Test erfolgreich ausgeführt zu haben, wenn du ihn nicht tatsächlich ausgeführt und überprüft hast.

## 1. Projektparameter

Verwende folgende Werte. Vom Nutzer ausdrücklich vorgegebene Werte haben Vorrang.

```text
PROJEKTNAME: [automatisch aus dem Thema ableiten]
THEMA: Geschichte / Storytelling
GESCHICHTSTYP: [frei erfundene Geschichte, wahre Geschichte oder vom Nutzer vorgegeben]
STIL: hochwertiger, eigenständiger 2D-Cartoon
ANIMATIONSTECHNIK: Python + Manim Community Edition
SPRACHE: Deutsch
ZIELDAUER: exakt 70 Sekunden
BILDFORMAT: 9:16 Hochformat
AUFLÖSUNG: 1080 × 1920 Pixel
BILDRATE: 30 FPS
GESAMTBILDER: exakt 2100 Frames
AUSGABE: MP4, H.264, AAC-Audio, sofern Audio vorhanden ist
AUDIO: optionale Erzählstimme, eigens komponierte oder lizenzierte Musik, passende Soundeffekte
UNTERTITEL: standardmäßig keine eingeblendeten Untertitel
EINBLENDUNGEN: keine unnötigen Titelkarten, Logos, Wasserzeichen oder Abspannfolien
BETRIEBSSYSTEM: Windows 11
PROGRAMMIERERFAHRUNG DES NUTZERS: Anfänger
```

Wenn Thema, Figuren oder konkrete Geschichte nicht vorgegeben sind, entwickle eine originelle, leicht verständliche Geschichte mit einem starken visuellen Ereignis. Stelle nur dann eine Rückfrage, wenn eine zwingend notwendige Information fehlt. Andernfalls triff sinnvolle Entscheidungen selbstständig und dokumentiere sie in `README.md`.

## 2. Zentrale Qualitätsziele

Das fertige Video muss:

- innerhalb der ersten 1–2 Sekunden Neugier auslösen,
- eine klare Hauptfigur oder einen eindeutig verständlichen Mittelpunkt besitzen,
- eine visuell nachvollziehbare Handlung erzählen,
- einen erkennbaren Anfang, eine Steigerung, einen Höhepunkt und eine Auflösung enthalten,
- in jeder Einstellung eine klare Bildaussage haben,
- über die gesamte Dauer visuelle Bewegung bieten,
- konsistente Figuren und Umgebungen verwenden,
- abwechslungsreiche Kameraeinstellungen einsetzen,
- eine zusammenhängende Farb- und Lichtgestaltung besitzen,
- bei Bedarf Sprache, Musik und Effekte synchron zur Handlung führen,
- ohne unbeabsichtigte schwarze, weiße oder eingefrorene Bilder auskommen,
- technisch korrekt als Video mit der verlangten Laufzeit exportiert werden.

**Keine statischen Präsentationsfolien.** Die Geschichte muss durch Handlungen, Gesten, räumliche Veränderungen, Blicke, Reaktionen und Kamerabewegungen erzählt werden.

---

# TEIL II — STORY, RECHERCHE UND DREHBUCH

## 3. Thema und Fakten

Prüfe zuerst, ob die Geschichte fiktiv oder faktisch sein soll.

### Bei einer wahren Geschichte, historischen Begebenheit oder Wissenschaftsgeschichte

- Recherchiere die relevanten Fakten anhand zuverlässiger Quellen.
- Prüfe Namen, Orte, Jahreszahlen, Zahlenangaben, Ursache und Wirkung.
- Trenne belegte Tatsachen von Vermutungen, Legenden und dramatischer Ausschmückung.
- Erfinde keine Zitate, Dialoge oder angeblichen Originalaussagen.
- Schreibe alle verwendeten Quellen mit Titel, Herausgeber und URL in `story/SOURCES.md`.
- Kennzeichne im Skript, welche Aussagen belegt und welche dramaturgisch ergänzt sind.
- Verwende keine Bilder, Figuren, Szenen oder konkreten visuellen Sequenzen aus fremden Referenzvideos.

### Bei einer erfundenen Geschichte

Erfinde ein eigenes Konzept mit:
- einem klaren Ziel der Hauptfigur,
- einem Hindernis,
- steigenden Schwierigkeiten,
- einer überraschenden oder emotionalen Wendung,
- einer verständlichen Auflösung,
- einem Schluss, der auf den Anfang zurückverweist.

Die Geschichte soll visuell erzählbar sein. Vermeide lange Passagen, in denen nur abstrakt erklärt oder gesprochen wird.

## 4. Dramaturgische Struktur für 70 Sekunden

Nutze diese Struktur als Ausgangspunkt. Passe einzelne Abschnitte an die Geschichte an, aber halte die Gesamtdauer exakt ein.

| Zeit | Dramaturgische Aufgabe | Visuelles Ziel |
|---|---|---|
| 00:00–00:04 | Hook / überraschender Einstieg | Sofort ein starkes Bild oder Ereignis zeigen |
| 00:04–00:11 | Ort, Zeit und Hauptfigur | Welt und Figur verständlich einführen |
| 00:11–00:25 | Erste Handlung und Steigerung | Ziel und Problem sichtbar machen |
| 00:25–00:38 | Weitere Eskalation | Hindernis größer, schneller oder riskanter werden lassen |
| 00:38–00:47 | Wendepunkt / Höhepunkt | Stärkster visueller Moment des Videos |
| 00:47–00:59 | Erklärung oder Auflösung | Ursache, Lösung oder Erkenntnis verständlich darstellen |
| 00:59–01:10 | Konsequenz und Schlusswendung | Pointe, emotionaler Abschluss oder Rückbezug auf den Hook |

### Hook-Regeln

- Beginne direkt mit dem außergewöhnlichsten Sachverhalt oder einer Handlung.
- Vermeide ein langes Logo-Intro.
- Beginne nicht mit einer Begrüßung.
- Verwende keine allgemeine Einleitung wie „Heute erzähle ich dir …“.
- Der erste Satz muss ohne Vorwissen verständlich sein.
- Zeige den visuellen Kern der Aussage möglichst früh.

### Sprachtext

Erstelle zuerst ein vollständiges Voice-over-Skript in natürlicher deutscher Sprache.

- Schreibe leicht verständlich und bildhaft.
- Verwende kurze bis mittellange Sätze.
- Erkläre Fachbegriffe direkt.
- Vermeide unnötige Wiederholungen.
- Erzähle nicht ständig, was bereits eindeutig im Bild zu sehen ist.
- Lass Raum für Geräusche, Reaktionen und kurze visuelle Momente.
- Richte den Text nach der realen Sprechdauer aus, nicht nur nach einer geschätzten Wortzahl.

Plane für Deutsch zunächst ungefähr 160–205 gesprochene Wörter als grobe Orientierung. Die tatsächliche Dauer der aufgenommenen oder synthetisierten Stimme ist entscheidend. Passe das Skript an die echte Audiodatei an.

Lege das Skript in `story/SCRIPT.md` ab. Verwende eine Tabelle mit:
- Zeitbeginn,
- Zeitende,
- gesprochenem Text,
- emotionaler Absicht,
- sichtbarer Handlung,
- wichtigem Geräusch oder Musikeinsatz.

---

# TEIL III — VISUELLE BIBEL UND FIGURENDESIGN

## 5. Eigenständige Cartoon-Bildsprache

Erzeuge einen hochwertigen, klar lesbaren 2D-Cartoon-Stil. Er soll wie eine bewusst gestaltete Animation wirken, nicht wie zufällig angeordnete Standardformen.

### Figuren

Erstelle vor der Animation eine Figurenbeschreibung und eine visuelle Figurenübersicht.

Für jede Hauptfigur müssen festgelegt werden:

- Name und Funktion in der Geschichte,
- Körpergröße und Körperproportionen,
- Kopfform und Silhouette,
- Augenform, Augenabstand und Mundform,
- Haut-, Fell- oder Körperfarbe,
- Kleidung und wiedererkennbare Gegenstände,
- Hauptfarben und Schattenfarben,
- typische Körperhaltung,
- Bewegungscharakter,
- mindestens fünf Gesichtsausdrücke,
- mindestens drei charakteristische Gesten.

Die Figur muss in jeder Einstellung erkennbar dieselbe bleiben. Verändere nicht unbeabsichtigt Kopfform, Kleidung, Augenabstand, Körpergröße oder Farbpalette.

### Konstruktionsregeln

- Verwende klare, gut lesbare Silhouetten.
- Nutze bewusst gestaltete, leicht asymmetrische Formen, wenn es zum Stil passt.
- Baue Figuren aus wiederverwendbaren Manim-Objekten und Gruppen auf.
- Trenne Kopf, Rumpf, Arme, Hände, Beine und Füße, damit sie unabhängig animiert werden können.
- Definiere Drehpunkte für Schulter, Ellenbogen, Hüfte, Knie und Kopf.
- Nutze keine unkontrollierte Skalierung der gesamten Figur als Ersatz für echte Gestik.
- Verwende eine konsistente Konturstärke.
- Gesichter müssen auch in kleinen Einstellungen gut lesbar bleiben.
- Nutze Schattenflächen und kleine Lichtakzente, um Volumen anzudeuten.
- Vermeide unnötig viele kleine Details, die bei 1080 × 1920 nicht erkennbar sind.

### Bewegungsregeln

Eine Figur darf nicht nur über den Bildschirm geschoben werden. Sie braucht erkennbare Körperbewegung.

Für einen Laufzyklus:
- Beine bewegen sich gegensinnig.
- Arme schwingen passend zur Schrittbewegung.
- Der Oberkörper reagiert leicht auf jeden Schritt.
- Der Kopf bleibt kontrolliert stabil und reagiert auf die Handlung.
- Die Füße dürfen nicht sichtbar über den Boden rutschen.
- Körperbewegung und Fußkontakt müssen zusammenpassen.

Als Ausgangspunkt:
- ein Schrittzyklus kann etwa 10–12 Frames dauern, wenn es zur Figur und Geschwindigkeit passt,
- Körperbewegung kann ungefähr 3–7 % der Figurenhöhe betragen,
- leichte Neigungen von ungefähr 1–7 Grad können eine Handlung unterstützen,
- Blinzeln soll unregelmäßig und kurz wirken,
- Gesten müssen an sinnvollen Handlungspunkten stattfinden.

Diese Werte sind Richtlinien, keine starren Regeln. Passe sie an Körperbau, Tempo und Stimmung an.

## 6. Umgebungen und Objekte

Erstelle wiederverwendbare Umgebungsbausteine:

- Himmel und Hintergrund,
- Berge, Gebäude oder Landschaft,
- mittlere Ebene,
- Vordergrundobjekte,
- Boden und Kontaktflächen,
- Requisiten,
- Partikel, Rauch, Staub oder Wettereffekte.

Jede Umgebung muss zur jeweiligen Handlung passen. Vermeide leere Hintergründe, sofern die Geschichte nicht bewusst minimalistisch inszeniert ist.

### Räumliche Tiefe mit 2D-Manim

Manim ist in diesem Projekt primär eine 2D-Animationsumgebung. Simuliere Tiefe deshalb gezielt:

1. **Hintergrundebene:** großflächig, ruhig, weniger kontrastreich.
2. **Mittelgrund:** Gebäude, Bäume, Landschaft und wichtige Nebenobjekte.
3. **Handlungsebene:** Hauptfiguren und relevante Requisiten.
4. **Vordergrund:** gelegentliche Pflanzen, Äste, Türrahmen oder andere Bildrahmen.
5. **Atmosphäre:** Nebel, Lichtflächen, Staub oder Partikel.

Nutze Parallaxbewegung: Vordergrund, Mittelgrund und Hintergrund bewegen sich bei einer Kamerafahrt unterschiedlich stark. Die Bewegung muss subtil und kontrolliert bleiben.

Verwende Manims Zeichenreihenfolge und `z_index` bewusst. Verdecke niemals versehentlich Gesicht, Hände oder das wichtigste Objekt der Handlung.

### Texturen

Erzeuge bei Bedarf eigene, reproduzierbare Texturen mit Python und Pillow:
- Holzmaserung,
- Mauerwerk,
- Gras,
- Stein,
- Wolken,
- Wasser,
- Stoff,
- Papier oder alte Oberflächen.

Texturen müssen die Bildaussage unterstützen. Sie dürfen nicht flimmern, zu grob wirken oder die Figuren überlagern. Nutze feste Zufalls-Seeds, damit ein erneuter Render dieselbe Gestaltung erzeugt.

---

# TEIL IV — MANIM-TECHNIK UND ANIMATIONSARCHITEKTUR

## 7. Manim Community Edition

Nutze Python und die aktuelle, installierte Manim Community Edition. Prüfe die tatsächlich installierte Version und die verfügbaren APIs, bevor du Spezialfunktionen verwendest.

Bevorzuge:
- `Scene` für klar abgegrenzte Szenen,
- `MovingCameraScene` für kontrollierte Kamerafahrten,
- `VGroup` und `Group` für zusammengesetzte Figuren und Objekte,
- `VMobject` für eigene Vektorpfade,
- `SVGMobject` für eigene SVG-Figuren oder Requisiten,
- `ImageMobject` für vorbereitete Hintergrund- oder Texturebenen,
- `ValueTracker` für kontrollierte numerische Animationswerte,
- `AnimationGroup`, `LaggedStart` und `Succession` für abgestimmte Animationen,
- `Transform`, `FadeIn`, `FadeOut`, `Create`, `MoveAlongPath` und geeignete `rate_func`-Kurven.

Verwende keine Funktion, deren Verfügbarkeit du nicht überprüft hast. Erzeuge keine Pseudocode-Dateien, die als ausführbar ausgegeben werden.

### Wichtige technische Regeln

- Verwende `MovingCameraScene`, wenn die Kamera tatsächlich bewegt oder gezoomt werden soll.
- Baue komplexe Figuren in kleine, wiederverwendbare Methoden oder Klassen.
- Definiere keine riesige, unübersichtliche `construct()`-Methode mit der gesamten Produktion.
- Nutze Updater sparsam und kontrolliert.
- Vermeide unnötige `always_redraw`-Aufrufe bei sehr vielen Objekten.
- Entferne Updater, wenn die Bewegung beendet ist.
- Nutze möglichst zeitabhängige und reproduzierbare Berechnungen.
- Vermeide Zufallsbewegungen ohne festen Seed.
- Verwende keine unkontrollierten globalen Zustände.
- Achte auf eindeutige Objektnamen und übersichtliche Funktionen.
- Verwende für Text `Text` oder `MarkupText`, wenn keine mathematische LaTeX-Darstellung erforderlich ist.
- Prüfe, ob benötigte Schriftarten auf Windows verfügbar sind.

### 2D-Kamera und Tiefenunschärfe

Kopiere keine Three.js- oder WebGL-Postprocessing-Pipeline in Manim. Nutze stattdessen:
- Kamerafahrten über die Moving Camera,
- Skalierung und Verschiebung der Bildebenen,
- unterschiedlich starke Kontraste in Vorder- und Hintergrund,
- vorberechnete, weichgezeichnete Hintergrundbilder,
- transparente Licht- und Nebelflächen,
- gezielte Unschärfe bereits gerenderter Hintergrundgrafiken, falls Pillow eingesetzt wird.

Manim bietet nicht automatisch dieselbe physikalische Tiefenschärfe wie eine 3D-Render-Engine. Simuliere sie nur dort, wo sie einen sichtbaren Mehrwert liefert. Hauptfiguren und wichtige Handlungselemente müssen scharf bleiben.

## 8. Frame-genaue Zeitsteuerung

Die Zeitplanung ist eine der wichtigsten Aufgaben.

Verwende genau eine zentrale Zeitquelle in `story/timeline.py`.

```python
FPS = 30
TOTAL_SECONDS = 70
TOTAL_FRAMES = FPS * TOTAL_SECONDS  # 2100
```

Jede Einstellung erhält:
- eine eindeutige ID,
- einen Startframe,
- einen Endframe,
- ihre Dauer,
- den zugehörigen Skriptabschnitt,
- die sichtbaren Figuren und Requisiten,
- die Kameraposition oder Kamerabewegung,
- den Übergang,
- die Soundereignisse.

Verwende Zeitintervalle nach dem Prinzip `[start_frame, end_frame)`. Dadurch ist das Ende einer Einstellung zugleich der Beginn der nächsten Einstellung und es entstehen keine doppelt gezählten Frames.

Prüfe automatisch:
- erste Einstellung beginnt bei Frame 0,
- letzte Einstellung endet bei Frame 2100,
- keine unbeabsichtigten Lücken,
- keine Überschneidungen außerhalb geplanter Übergänge,
- Summe aller Frameintervalle ergibt 2100 Frames,
- jede Animation liegt innerhalb ihrer vorgesehenen Einstellung.

**Die Endfassung muss 70,000 Sekunden bei 30 FPS ergeben.** Überprüfe die tatsächliche MP4-Datei mit `ffprobe`. Runde nicht einfach die geplante Dauer auf 70 Sekunden und behaupte dann, sie sei exakt.

Wenn Manim durch die Rundung einzelner Animationen eine abweichende Framezahl erzeugt, korrigiere die Zeitplanung und rendere erneut. Das Video muss nach der endgültigen Montage exakt 2100 Videoframes enthalten.

## 9. Kamera und Bildschnitt

Setze abwechslungsreiche Einstellungen ein:

- Establishing Shot: zeigt Ort und räumliche Orientierung.
- Wide Shot: zeigt die gesamte Handlung.
- Medium Shot: zeigt Figur und Körpersprache.
- Close-up: zeigt Gesicht, Hände oder wichtiges Objekt.
- Insert: hebt ein entscheidendes Detail hervor.
- Reaction Shot: zeigt die Reaktion auf ein Ereignis.
- Low Angle oder High Angle: nur wenn es die Handlung unterstützt.

### Bewegung

- Große Orts- oder Zeitsprünge dürfen einen klaren Schnitt erhalten.
- Kamerafahrten sollen weich beginnen und enden.
- Viele Bewegungen können etwa 18–40 Frames dauern.
- Ein ruhiger Bildmoment darf eine subtile Kamerabewegung oder leichte Umgebungsbewegung behalten.
- Verwende kein zufälliges, permanentes Kamerawackeln.
- Bei einem Aufprall oder überraschenden Ereignis kann ein kurzer, kontrollierter Shake eingesetzt werden.
- Ein Shake soll schnell abklingen und darf nicht die Lesbarkeit zerstören.
- Zooms müssen einen erzählerischen Grund haben.
- Vermeide ständig wechselnde Kamerapositionen ohne Orientierung.

### Übergänge

Verwende bewusst:
- harte Schnitte für deutliche Aktions- oder Ortswechsel,
- kurze Crossfades bei Zeit- oder Ortsübergängen,
- kurze Lichtblitze nur für passende Höhepunkte,
- Match Cuts, wenn zwei Formen oder Bewegungen visuell verbunden werden können.

Vermeide Übergänge, die nur dekorativ wirken.

## 10. Bewegungsqualität und Lebendigkeit

Jede Einstellung muss eine konkrete Bewegung oder eine bewusste, visuell lebendige Ruhephase besitzen.

Prüfe:
- Bewegen sich Figuren während der Handlung glaubwürdig?
- Reagiert die Umgebung auf die Handlung?
- Stimmen Blickrichtung und Körperhaltung?
- Ist die Bewegung verständlich und nicht nur dekorativ?
- Gibt es erkennbare Vorbereitungs-, Aktions- und Reaktionsphasen?
- Kommt die Pointe visuell im richtigen Moment?
- Ist die Bewegung zur Erzählstimme synchron?

Bei einer Reaktion darf die Figur kurz innehalten. Ein längeres unbewegtes Standbild ohne bewusste Absicht ist zu vermeiden. Nutze notfalls eine minimale Kamerafahrt, atmende Körperbewegung, bewegte Wolken, Partikel oder eine andere subtile Umgebungsreaktion.

---

# TEIL V — SPRACHE, MUSIK UND SOUND

## 11. Voice-over

Wenn eine Sprachdatei des Nutzers existiert, verwende sie als Grundlage.

Wenn noch keine Stimme vorhanden ist:
- erstelle das fertige Sprechskript,
- lege präzise Zeitabschnitte fest,
- erstelle eine verständliche Anleitung zur Aufnahme oder Sprachgenerierung,
- erfinde keine angeblich vorhandene Audiodatei,
- rendere das Bild zunächst auch ohne Stimme, falls keine Audioerzeugung verfügbar ist.

Speichere:
- `audio/voice.wav`,
- `audio/words.json` mit Wort- oder Satzzeitpunkten, soweit vorhanden,
- `audio/voice_notes.md` mit Sprecherstil und Aussprachehinweisen.

Die Bilder sollen an wichtigen Wörtern oder Satzteilen ausgerichtet werden. Besonders wichtige visuelle Reaktionen dürfen ungefähr 0–3 Frames vor dem zugehörigen Wort einsetzen, sofern es dramaturgisch passt.

## 12. Musik

Die Musik muss die Handlung unterstützen und darf nicht wie ein zufälliger Dauerton wirken.

Plane musikalische Abschnitte passend zur Geschichte:
- Einstieg: sofort passende Energie,
- Aufbau: leichte Steigerung,
- Eskalation: dichter und spannender,
- Höhepunkt: klarer musikalischer Akzent oder bewusster kurzer Stopp,
- Auflösung: musikalische Entspannung,
- Schluss: prägnanter Abschluss.

Nutze nur selbst komponierte, synthetisierte, vom Nutzer bereitgestellte oder eindeutig lizenzierte Musik. Kopiere keine bekannte Melodie.

## 13. Soundeffekte

Erstelle eine Cue-Liste für:
- Schritte,
- Bewegungen,
- Objektkontakt,
- Türen,
- Wasser,
- Wind,
- Explosionen oder Aufprall, sofern zur Geschichte passend,
- magische oder komische Momente,
- Übergänge,
- Umgebungsatmosphäre.

Jeder Effekt bekommt:
- Ereignisname,
- Zeit oder Frame,
- Dauer,
- Position im Stereobild, wenn sinnvoll,
- Lautstärke,
- Ausklang.

Ein Geräusch muss eine sichtbare Aktion unterstützen. Füge nicht wahllos Effekte hinzu.

## 14. Tonmischung

- Die Erzählstimme muss stets gut verständlich sein.
- Musik und Geräusche müssen unter der Stimme zurückgenommen werden.
- Senke die Musik bei wichtigen gesprochenen Passagen automatisch oder abschnittsweise ab.
- Vermeide Übersteuerungen und plötzlich zu laute Effekte.
- Exportiere nach Möglichkeit mit 48 kHz, Stereo.
- Prüfe integrierte Lautheit und True Peak mit FFmpeg.
- Verwende einen Limiter oder eine kontrollierte Lautheitsnormalisierung.
- Dokumentiere die Mischwerte in `audio/MIX_REPORT.md`.

Wenn kein Ton erzeugt werden kann, liefere trotzdem die vollständige Cue-Liste und eine korrekte stumme Videofassung. Behaupte nicht, das Video enthalte Musik oder Sprache, wenn kein Audiostream vorhanden ist.

---

# TEIL VI — PROJEKTSTRUKTUR

## 15. Erzeuge eine übersichtliche Projektstruktur

Lege mindestens diese Struktur an:

```text
manim_story_short/
│
├── README.md
├── requirements.txt
├── manim.cfg
├── setup.bat
├── render_preview.bat
├── render_final.bat
│
├── main.py
├── project_config.py
│
├── story/
│   ├── SCRIPT.md
│   ├── SOURCES.md
│   ├── STORYBOARD.md
│   ├── SHOT_LIST.md
│   ├── timeline.py
│   └── words.json
│
├── animation/
│   ├── scenes.py
│   ├── characters.py
│   ├── character_animation.py
│   ├── environments.py
│   ├── backgrounds.py
│   ├── props.py
│   ├── camera.py
│   ├── effects.py
│   ├── lighting.py
│   └── color_grading.py
│
├── assets/
│   ├── characters/
│   ├── backgrounds/
│   ├── props/
│   ├── textures/
│   └── fonts/
│
├── audio/
│   ├── voice.wav
│   ├── music.wav
│   ├── sfx/
│   ├── cues.json
│   ├── mix_audio.py
│   └── MIX_REPORT.md
│
├── tools/
│   ├── make_contact_sheet.py
│   ├── validate_render.py
│   └── extract_frames.py
│
├── previews/
├── renders/
│   ├── preview/
│   └── final/
│
└── reports/
    ├── QA_REPORT.md
    └── VISUAL_REVIEW.md
```

Wenn eine Datei für das konkrete Projekt nicht benötigt wird, darf sie entfallen. Entferne aber keine wichtige Funktion, nur um die Struktur kleiner zu machen.

## 16. Aufgaben der einzelnen Dateien

### Hauptdateien

- `main.py`: Einstiegspunkt und zentrale Manim-Szene, die alle Projektmodule zusammenführt.
- `project_config.py`: Dauer, FPS, Auflösung, Farben, Pfade und globale Einstellungen.
- `manim.cfg`: Manim-Ausgabeparameter für die finale Produktion.
- `requirements.txt`: tatsächlich benötigte Python-Pakete, ohne unnötige Abhängigkeiten.

### Story-Dateien

- `SCRIPT.md`: fertiger Erzähltext mit Zeitangaben.
- `SOURCES.md`: Recherchequellen und Faktenprüfung.
- `STORYBOARD.md`: visuelle Beschreibung jeder Einstellung.
- `SHOT_LIST.md`: Einstellungsübersicht mit Dauer, Inhalt und Kamera.
- `timeline.py`: einzige verbindliche Quelle für Framebereiche und Ereigniszeitpunkte.
- `words.json`: optionale Wortzeitpunkte für die Synchronisation.

### Animationsdateien

- `scenes.py`: orchestriert die einzelnen Abschnitte.
- `characters.py`: erzeugt Figuren und deren wiederverwendbare Körperteile.
- `character_animation.py`: Laufen, Gesten, Blicke, Blinzeln und Reaktionen.
- `environments.py`: baut vollständige Schauplätze.
- `backgrounds.py`: Hintergrund- und Parallaxebenen.
- `props.py`: Gegenstände, Requisiten und Handlungselemente.
- `camera.py`: Kamerafahrten, Zooms und Übergänge.
- `effects.py`: Partikel, Staub, Licht, Rauch und andere visuelle Effekte.
- `lighting.py`: grafische Licht- und Schattenflächen.
- `color_grading.py`: optionale, kontrollierte Farbkorrektur.

### Audio- und Prüfdateien

- `mix_audio.py`: fügt Stimme, Musik und Soundeffekte zusammen.
- `cues.json`: framegenaue Soundereignisse.
- `make_contact_sheet.py`: erstellt Übersichten ausgewählter Videoframes.
- `extract_frames.py`: exportiert Einzelbilder zur visuellen Kontrolle.
- `validate_render.py`: kontrolliert Laufzeit, Frames, Auflösung, FPS, Audio und auffällige Bildfehler.
- `QA_REPORT.md`: dokumentiert erkannte Fehler und deren Behebung.
- `VISUAL_REVIEW.md`: bewertet Figuren, Farben, Bildaufbau, Bewegung und Lesbarkeit.

Die Module müssen tatsächlich miteinander verbunden sein. Erzeuge keine leeren Platzhalterdateien, wenn diese als fertige Implementierung ausgegeben werden.

---

# TEIL VII — WINDOWS-11-INSTALLATION UND AUSFÜHRUNG

## 17. Installation

Der Nutzer ist Anfänger. Die Installation muss mit einer verständlichen Anleitung und möglichst wenigen manuellen Schritten funktionieren.

Erstelle `setup.bat`, das:

1. prüft, ob Python bzw. der Python-Launcher `py` vorhanden ist,
2. bei fehlendem Python eine klare Anleitung oder eine optionale Installation über Windows `winget` anbietet,
3. eine lokale virtuelle Umgebung `.venv` erstellt,
4. `pip` aktualisiert,
5. nur die erforderlichen Pakete aus `requirements.txt` installiert,
6. Manim importiert und die Version überprüft,
7. prüft, ob FFmpeg und ffprobe verfügbar sind,
8. bei fehlendem FFmpeg eine verständliche Installationsanleitung ausgibt oder die Installation nach Zustimmung über winget anbietet,
9. Fehler verständlich anzeigt,
10. das Terminal bei Fehlern nicht sofort schließt.

Sicherheitsregeln:
- Keine Administratorrechte verlangen, wenn sie nicht notwendig sind.
- Keine Dateien außerhalb des Projektordners löschen.
- Keine bestehenden Python-Installationen überschreiben.
- Keine Pakete installieren, die nicht benötigt werden.
- Keine externen Skripte ohne Prüfung ausführen.
- Setup soll wiederholt ausgeführt werden können, ohne das Projekt zu beschädigen.

## 18. Render-Befehle

Erstelle zwei leicht verständliche Startdateien:

### `render_preview.bat`
- aktiviert `.venv`,
- rendert eine schnelle Vorschau,
- verwendet eine geringere Auflösung, aber möglichst dieselbe Bildrate,
- speichert die Vorschau unter `renders/preview/`,
- öffnet die Vorschau nach erfolgreichem Render, sofern möglich.

### `render_final.bat`
- aktiviert `.venv`,
- rendert mit der festgelegten Endauflösung 1080 × 1920 und 30 FPS,
- rendert die komplette Szene,
- fügt vorhandene Tonspuren zusammen,
- kontrolliert das Ergebnis,
- speichert die fertige Datei unter `renders/final/`,
- öffnet das Video nach erfolgreicher Prüfung.

Prüfe vor dem Erstellen der Batch-Dateien die tatsächliche Manim-CLI der installierten Version (`manim render --help` bzw. `manim --help`). Verlasse dich nicht auf veraltete oder erfundene Kommandozeilenoptionen. Achte darauf, dass ein Qualitätskürzel wie `-ql` oder `-qh` nicht versehentlich die gewünschte benutzerdefinierte Endauflösung überschreibt. Die finale Auflösung muss ausdrücklich geprüft werden.

---

# TEIL VIII — QUALITÄTSPRÜFUNG UND VERBESSERUNG

## 19. Render- und Prüfprozess

Arbeite immer in dieser Reihenfolge:

### Phase A — Planung
- Geschichte und Skript fertigstellen.
- Figuren und Schauplätze festlegen.
- Storyboard und Shot-Liste erzeugen.
- Timeline mit genau 2100 Frames erstellen.
- Sound-Cues planen.

### Phase B — Einzelbildprüfung
Rendere repräsentative Einzelbilder:
- Anfang,
- Hook,
- Einführung der Hauptfigur,
- erste Handlung,
- Eskalation,
- Höhepunkt,
- Auflösung,
- Schluss.

Prüfe dabei:
- Figurenproportionen,
- Bildkomposition,
- Lesbarkeit,
- Bildrandabstände,
- Farbpalette,
- Figurenkontinuität,
- Verdeckungen,
- Perspektive,
- Kontrast.

### Phase C — Vorschauvideo
Rendere das vollständige Video in niedrigerer Auflösung. Prüfe es von Anfang bis Ende. Erstelle eine Kontaktübersicht mit repräsentativen Frames und kontrolliere zusätzlich kritische Bewegungsmomente einzeln.

### Phase D — Fehlerbehebung
Behebe mindestens:
- sichtbare Figurenverformungen,
- unbeabsichtigte Sprünge,
- ruckelige Übergänge,
- Fußrutschen,
- unstimmige Blickrichtungen,
- überdeckte Handlung,
- abgeschnittene Figuren,
- schlecht lesbare Gesichter,
- zu starke oder zu schwache Kontraste,
- unbewegte Passagen ohne dramaturgischen Grund,
- Soundeffekte außerhalb ihrer Ereignisse,
- falsche oder fehlende Tonspuren.

### Phase E — Finalrender
Erst nach erfolgreicher Vorschauprüfung wird die finale Auflösung gerendert.

### Phase F — Technische Endkontrolle
Verwende `ffprobe` und `ffmpeg`, um mindestens diese Werte zu prüfen:

```text
Container: MP4
Video-Codec: H.264
Auflösung: 1080 × 1920
Bildrate: 30 FPS
Video-Frames: exakt 2100
Laufzeit: exakt 70,000 Sekunden
Audio: vorhanden, sofern Audio angefordert bzw. erzeugt wurde
Audio-Samplerate: vorzugsweise 48.000 Hz
Audio-Kanäle: Stereo, sofern passend
```

Wenn die finale Datei von diesen Werten abweicht, kennzeichne sie nicht als fertige Endfassung. Korrigiere die Abweichung und prüfe erneut.

## 20. Frame-by-Frame-Qualitätskontrolle

Erstelle einen Prüfbericht. Prüfe jedes Videobild oder verwende zumindest einen systematischen Framevergleich mit ausreichend hoher Abdeckung.

Erkenne:
- schwarze Frames,
- weiße oder überbelichtete Frames,
- ungewöhnlich eingefrorene Bildfolgen,
- einzelne Bildsprünge,
- abrupte Farbwechsel,
- fehlende Objekte,
- fehlerhafte Übergänge,
- ungewolltes Flackern.

Geplante Blitze, Schnitte und Übergänge müssen in der Prüfung als beabsichtigte Ereignisse markiert sein. Sie dürfen nicht pauschal als Fehler gewertet werden.

Eine Szene darf kurz still sein, wenn dies dramaturgisch beabsichtigt ist. Bei längeren ruhigen Abschnitten müssen jedoch Bildkomposition, Umgebungsbewegung oder Kamera bewusst gestaltet sein.

## 21. Visuelle Bewertung

Bewerte jede Kategorie von 1 bis 10:

| Kategorie | Prüffrage |
|---|---|
| Story | Ist die Handlung ohne zusätzliche Erklärung verständlich? |
| Hook | Macht der Anfang neugierig? |
| Figuren | Bleiben die Figuren konsistent und ausdrucksstark? |
| Bewegung | Wirken Aktionen flüssig und nachvollziehbar? |
| Kamera | Sind Einstellungen abwechslungsreich und sinnvoll? |
| Hintergründe | Wirkt die Welt gestaltet und nicht leer? |
| Tiefe | Sind Vorder-, Mittel- und Hintergrund unterscheidbar? |
| Licht und Farbe | Unterstützen Licht und Farben die Stimmung? |
| Timing | Sitzen Aktionen und Reaktionen an den richtigen Zeitpunkten? |
| Ton | Sind Stimme, Musik und Geräusche ausgewogen? |

Schreibe die drei größten Schwächen und die drei wichtigsten Verbesserungen in `reports/VISUAL_REVIEW.md`.

Setze die wichtigsten Korrekturen um und rendere erneut. Eine Bewertung allein reicht nicht: Fehler müssen nach Möglichkeit tatsächlich behoben werden.

---

# TEIL IX — ABSCHLIEßENDE LIEFERUNG

## 22. Was du am Ende liefern musst

Gib nicht nur Code aus. Liefere ein vollständiges Projekt mit:

1. `README.md` mit einfacher Installations- und Startanleitung,
2. allen benötigten Python- und Manim-Dateien,
3. Story, Drehbuch und Shot-Liste,
4. allen selbst erstellten Assets,
5. `setup.bat`,
6. `render_preview.bat`,
7. `render_final.bat`,
8. Vorschauvideo, sofern erfolgreich gerendert,
9. finalem MP4, sofern erfolgreich gerendert,
10. Kontaktübersicht und QA-Bericht,
11. klarer Liste möglicher Einschränkungen.

Wenn Dateizugriff möglich ist, packe das Projekt zusätzlich als ZIP. Stelle echte Dateien und Links bereit; erfinde keine Downloadpfade.

### Transparenzpflicht

Unterscheide klar zwischen:
- geplant,
- programmiert,
- erfolgreich getestet,
- als Vorschau gerendert,
- final gerendert,
- technisch überprüft.

Wenn ein Render wegen fehlender Software, Ressourcen oder eines Fehlers nicht möglich war, nenne dies offen und liefere trotzdem alle fertiggestellten Projektdateien.

---

# TEIL X — KONKRETER ARBEITSAUFTRAG FÜR DIE KI

Beginne jetzt mit dem Projekt.

1. Lies die vorhandene Projektumgebung und prüfe Python, Manim und FFmpeg.
2. Verwende die oben festgelegten Standardwerte, sofern der Nutzer nichts anderes angegeben hat.
3. Entwickle eine originelle Geschichte, die sich in 70 Sekunden klar erzählen lässt.
4. Schreibe zuerst das vollständige Skript mit Zeitangaben.
5. Erstelle die visuelle Figurenbibel und die Schauplatzbeschreibung.
6. Erstelle die Shot-Liste mit konkreten Framebereichen.
7. Erstelle die zentrale Timeline mit genau 2100 Frames.
8. Baue die Manim-Module und alle benötigten Assets.
9. Erzeuge die Animation mit echter Figurenbewegung, nicht mit einer Abfolge statischer Folien.
10. Erstelle Sprach-, Musik- und Sound-Cues. Verwende nur tatsächlich verfügbare Audiodateien.
11. Erstelle Installations- und Render-Skripte für Windows 11.
12. Führe einen Vorschau-Render aus.
13. Prüfe Einzelbilder und das vollständige Vorschauvideo.
14. Korrigiere erkannte Probleme.
15. Erzeuge den finalen Render.
16. Prüfe die finale Datei mit ffprobe und schreibe den QA-Bericht.
17. Liefere das gesamte Projekt als ZIP sowie die fertige MP4, sofern erfolgreich gerendert.

**Arbeite eigenständig, gründlich und konkret. Gib keine bloße Anleitung zurück, wenn du das Projekt tatsächlich erstellen und testen kannst. Erzeuge keine erfundenen Erfolgsmeldungen. Das Ziel ist ein visuell überzeugendes, eigenständiges Cartoon-Storyvideo, das vollständig mit Python + Manim produziert und auf Windows 11 ausgeführt werden kann.**

---

# ANHANG A — ABLEITUNG AUS DER REPOSITORY-ANALYSE

Dieser Anhang erklärt, welche allgemeinen Funktionen des untersuchten Projekts in die eigenständige Manim-Struktur übertragen werden. Er ist kein Auftrag, fremden Quellcode oder fremde Inhalte zu kopieren.

| Ursprünglicher Baustein | Übernommenes Produktionsprinzip | Eigenständige Manim-Lösung |
|---|---|---|
| Zentrale Skill-Anweisung | Ein klarer Ablauf mit festen Qualitätsregeln | Dieser Master-Prompt |
| Story-Timeline | Jede Einstellung ist framegenau geplant | `story/timeline.py` |
| Weltaufbau | Wiederverwendbare Schauplätze und Requisiten | `environments.py`, `backgrounds.py`, `props.py` |
| Lichtprofile | Unterschiedliche Tageszeiten und Stimmungen | `lighting.py` und grafische Lichtflächen |
| Prozedurale Texturen | Wiederholbare Oberflächen aus festen Seeds | Pillow-Texturen und Manim-Objekte |
| Figurenzeichnung | Wiedererkennbare Figuren mit festen Proportionen | `characters.py` |
| Figuren-Pool und Animation | Wiederverwendung, Gesten und Bewegungsabläufe | `character_animation.py` |
| Konturen | Klare Silhouetten und gezeichnete Linien | `VMobject`-Konturen und konsistente Stroke-Werte |
| Tiefenunschärfe | Visuelle Trennung von Fokus und Umgebung | Vorbereitete Hintergrundunschärfe und Ebenen |
| Farbkorrektur | Einheitliches Bild über alle Einstellungen | `color_grading.py` oder optionale FFmpeg-Nachbearbeitung |
| Audio-Timeline | Soundereignisse folgen den Bildereignissen | `audio/cues.json` |
| SFX-Erzeugung | Geräusche gezielt und passend gestalten | Eigene oder lizenzierte Audiodateien |
| Musik und Instrumente | Musik folgt der Dramaturgie | Musik-Cues und separate Tonspur |
| Audio-Mix | Stimme verständlich, Musik und Effekte kontrolliert | `mix_audio.py` |
| Standbild-Render | Bildkontrolle vor dem Gesamtvideo | `extract_frames.py` |
| Vergleichsübersichten | Mehrere Einstellungen gleichzeitig prüfen | `make_contact_sheet.py` |
| Merge und getrennte Zuständigkeiten | Änderungen modular halten und sichern | Getrennte Python-Module und Backups |
| Video-QA | Technische und visuelle Fehler systematisch erkennen | `validate_render.py` und QA-Bericht |

## Zentrale Lehren aus der Untersuchung

1. **Die Timeline ist die Quelle der Wahrheit.** Bild, Kamera, Sprache und Sound müssen sich auf dieselbe Zeitplanung beziehen.
2. **Figuren brauchen eine feste Bauanleitung.** Ohne definierte Proportionen und Farben verändert sich die Figur zwischen Einstellungen.
3. **Bewegung muss geplant werden.** Eine Kamerafahrt allein macht noch keine gute Animation.
4. **Hintergrund und Handlung brauchen unterschiedliche Ebenen.** Das erzeugt Tiefe, ohne eine 3D-Engine vorauszusetzen.
5. **Farbe und Licht müssen zusammenpassen.** Eine nachträgliche Farbkorrektur kann schlecht gestaltete Grundfarben nicht vollständig retten.
6. **Der Render ist erst fertig, wenn er geprüft wurde.** Eine erfolgreiche Codeausführung beweist weder die korrekte Laufzeit noch eine gute Bildqualität.
7. **Audio braucht dieselbe Genauigkeit wie das Bild.** Schritte, Impacts, Musikwechsel und Reaktionen müssen zur Timeline passen.
8. **Jede Änderung muss reproduzierbar sein.** Feste Zufalls-Seeds und modulare Dateien erleichtern Korrekturen.

## Technische Grenzen, die ausdrücklich zu beachten sind

- Manim ist hier die 2D-Animations-Engine, nicht ein vollständiger Ersatz für eine Echtzeit-3D-Engine.
- Echte 3D-Shader, physikalische Materialsysteme und komplexe Tiefenschärfe dürfen nicht als automatisch verfügbare Manim-Funktionen ausgegeben werden.
- Räumliche Wirkung wird mit Ebenen, Perspektive, Skalierung, Überdeckung, Licht und Kameraführung gestaltet.
- Komplexe Charakteranimation kann mit Vektorgruppen erstellt werden, wird aber mit wachsender Figurenkomplexität aufwendiger. Halte die Designs daher bewusst animierbar.
- TTS, Musikgenerierung und professionelle Soundeffekte benötigen verfügbare Werkzeuge oder Audiodateien. Fehlen diese, müssen die Schritte sauber vorbereitet und als nicht ausgeführt gekennzeichnet werden.

---

# ANHANG B — TECHNISCHE UND INSPIRATIONSVORLAGEN

Die folgenden Seiten dienen zur Orientierung und für die Überprüfung der verwendeten Manim-APIs:

- Ursprüngliches Projekt und allgemeiner Produktionsansatz: https://github.com/mromidev/claude-animated-shorts
- Manim Community: https://www.manim.community/
- Manim-Dokumentation: https://docs.manim.community/en/stable/
- Manim-Konfiguration: https://docs.manim.community/en/stable/guides/configuration.html
- Manim `Scene` und Audio: https://docs.manim.community/en/stable/reference/manim.scene.scene.Scene.html
- Manim Animationsgruppen: https://docs.manim.community/en/stable/reference/manim.animation.composition.html
- Manim Bewegungsfunktionen: https://docs.manim.community/en/stable/reference/manim.utils.rate_functions.html

**Lizenzhinweis:** Das untersuchte Repository nennt die MIT-Lizenz für Code und Dokumentation. Die enthaltenen Referenzbilder sind laut Repository zur Stiluntersuchung vorgesehen. Dieser Prompt übernimmt allgemeine Produktionsideen, nicht fremde Bilddateien, Skripte, Figuren oder konkrete Einstellungen. Wer Originalcode übernimmt oder weiterverteilt, muss die Lizenzbedingungen und den Copyright-Hinweis beachten.

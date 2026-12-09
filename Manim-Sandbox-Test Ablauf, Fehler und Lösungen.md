# Manim-Sandbox-Test: Ablauf, Fehler und Lösungen

Stand: 09.12.2026 · Testumgebung: Chat-Sandbox von Claude · Zweck: Nachschlagewerk für spätere Tests des Projekts „Create-2d-Ai-Videos-With-Manim“

## 1. Ziel des Tests

Geprüft wurde, ob ein KI-Chat ein kurzes Manim-Video **selbst rendern** und als MP4 zum Download liefern kann, ohne dass der Nutzer etwas installiert. Testumfang: 3 Sekunden, 1080 × 1920 (9:16), 30 FPS, eine Cartoon-Figur mit Laufzyklus vor einem einfachen Hintergrund.

**Ergebnis in einem Satz:** Installation und Rendern funktionieren; zwei Probleme (fehlende Systembibliotheken und ein Rigging-Fehler) mussten behoben werden. Offline-Stimme, Musik, Audio-Mix und das Zusammenfügen mehrerer Shots funktionieren ebenfalls (Test 2); lange und komplexe Szenen sind noch ungetestet.

## 2. Umgebung

| Punkt | Wert |
| --- | --- |
| Python | 3.12.3 |
| ffmpeg / ffprobe | bereits vorhanden |
| CPU / RAM | 1 Kern, ca. 4 GB |
| Rechte | root (apt-get möglich) |
| Manim | Community Edition 0.22.1 (per pip installiert) |
| Netzwerk | nur wenige Domains erlaubt (u. a. PyPI, npm, GitHub, Ubuntu-Archiv) |
| Befehlslimit | 300 Sekunden pro Bash-Aufruf, Hintergrundprozesse werden beendet |
| Dateisystem | wird zwischen Aufgaben zurückgesetzt (Installation muss wiederholt werden) |

## 3. Chronologischer Ablauf

1. **Umgebung prüfen:** Python, ffmpeg, CPU und RAM abgefragt. Manim war nicht installiert.
2. **Erster Installationsversuch:** `pip install manim` schlug fehl (Fehler 1, siehe unten).
3. **Systembibliotheken installiert** (`apt-get`), danach zweiter Versuch: Erfolg in ca. 27 Sekunden.
4. **Testszene geschrieben** (`test_scene.py`): Figur aus Rechtecken und Kreisen, Laufzyklus über einen `ValueTracker` und einen Updater, Hintergrund aus Himmel, Sonne, Hügeln und Boden.
5. **Erster Render:** erfolgreich in ca. 3,9 Sekunden, ffprobe-Werte korrekt.
6. **Sichtprüfung per Contact Sheet** (4 Frames nebeneinander): Figur war kaputt (Fehler 2).
7. **Fehler behoben und neu gerendert:** ca. 4,3 Sekunden, ffprobe-Werte wieder korrekt.
8. **Zweite Sichtprüfung:** Figur zusammenhängend, Arme und Beine schwingen gegensinnig.
9. **Ausgabe:** `manim_test_3s.mp4` bereitgestellt.

## 4. Fehler und Behebung

### Fehler 1: `pip install manim` bricht ab

**Symptom:** Die Installation endete mit „RequiredDependencyException: pangocairo >= 1.30.0 is required“.

**Ursache:** Manim braucht die Python-Pakete `manimpango` und `pycairo`. Diese werden beim Installieren kompiliert und benötigen die Entwicklerdateien von Pango und Cairo als **Systembibliotheken**. Sie waren nicht vorhanden. Das ist kein Manim-Fehler, sondern eine fehlende Systemabhängigkeit.

**Behebung:**

```bash
apt-get update -qq
apt-get install -y -qq libpango1.0-dev libcairo2-dev pkg-config python3-dev
pip install manim --break-system-packages
```

**Ergebnis:** Manim 0.22.1 lief nach ca. 27 Sekunden. Das Ubuntu-Archiv war im Netzwerk erlaubt, deshalb funktionierte `apt-get`.

**Merke:** Auf einer frischen Linux-Umgebung immer zuerst die Systembibliotheken installieren, dann Manim. Der Schritt gehört in jedes Setup-Skript. Eine LaTeX-Installation war für den Test nicht nötig, weil nur `Text`-freie Formen verwendet wurden.

### Fehler 2: Figur zerfällt (Arme und Beine lösen sich vom Körper)

**Symptom:** Im ersten Render schwebten Arme und Beine an festen Stellen im Bild. Nur Kopf und Körper bewegten sich. Die Figur lief nicht, sondern wirkte auseinandergerissen.

**Ursache:** Beim Bau der Figur wurden die Drehpunkte (Hüfte, Schulter) und Kopien der Gliedmaßen in den **ursprünglichen Koordinaten** gespeichert. Danach wurde die Figur mit `move_to` und `scale(0.9)` verschoben bzw. skaliert und vom Updater weiterbewegt. Bei jedem Frame setzte der Updater die Gliedmaßen aus der alten Kopie neu und drehte sie um den alten, nicht mitgewanderten Drehpunkt. Dadurch landeten sie am alten Ort, während der Körper schon woanders war.

**Behebung (kleinste wirksame Änderung):**

1. Beim Bau die Körpermitte als `rest_body` speichern.
2. Bei jedem Frame den Versatz `off = body.get_center() - rest_body` berechnen und die gedrehte Gliedmaße um diesen Versatz verschieben.
3. Das `scale(0.9)` entfernen, weil die gespeicherten Drehpunkte sonst wieder nicht stimmen.

```python
self.rest_body = self.body.get_center().copy()
# in pose():
off = self.body.get_center() - self.rest_body
m.become(self.rest[name].copy().rotate(ang, about_point=piv).shift(off))
```

**Ergebnis:** Die Figur blieb zusammenhängend, die Beine schwangen gegensinnig, die Arme gegenläufig dazu.

**Merke (Designregel für spätere Figuren):**

- Nie Drehpunkte in absoluten Koordinaten speichern und danach die Figur verschieben oder skalieren.
- Besser: Drehpunkte immer **relativ zum Körper** berechnen oder die Figur direkt in ihrer Endgröße bauen.
- Das offene Restproblem: Mit der aktuellen Lösung funktioniert Verschieben, aber **Skalieren** weiterhin nicht. Für ein echtes Rig sollten Gliedmaßen in einer Hierarchie (Körper → Oberarm → Unterarm) hängen, statt aus Kopien zusammengesetzt zu werden.

### Beobachtungen ohne Fehlerstatus

- **Toter Code:** In der Testszene blieb eine ungenutzte Funktion (`upd`) stehen. Sie hat keinen Einfluss, gehört aber beim nächsten Mal entfernt.
- **Figur ist im ersten Frame abgeschnitten:** Das ist gewollt, weil sie bei x = -6 außerhalb des Bildes (halbe Breite 4,5) startet und hineinläuft.
- **Nebenbei bemerkt:** Beim Lesen der GitHub-Notes lehnte das Abrufwerkzeug die normale GitHub-Adresse ab. Der Raw-Link (`raw.githubusercontent.com/...`) funktionierte. Das hat nichts mit Manim zu tun.

## 5. Wichtigste Erkenntnis: ffprobe allein reicht nicht

Beim ersten Render waren **alle technischen Werte korrekt** (1080 × 1920, 30 FPS, 90 Frames, 3,000 s), obwohl das Bild fehlerhaft war. Den Rigging-Fehler hat erst die **Sichtprüfung** gezeigt. Für spätere Tests gilt deshalb: Technische Prüfung (ffprobe) und visuelle Prüfung (Contact Sheet) immer **beide** durchführen.

## 6. Messwerte

| Messung | Wert |
| --- | --- |
| Installation Manim (nach apt) | ca. 27 s |
| Render 1 (mit Fehler) | ca. 3,9 s für 3 s Video |
| Render 2 (korrigiert) | ca. 4,3 s für 3 s Video |
| Frames | 90 (3,000 s bei 30 FPS) |
| Dateigröße Render 1 | ca. 145 KB |
| Codec | H.264 |

Hinweis: Die Szene war sehr einfach. Eine Hochrechnung auf 70 Sekunden (grob 90 bis 100 Sekunden) gilt nur für ähnlich einfache Szenen. Szenen mit vielen Objekten, Texturen oder Effekten rendern deutlich langsamer. Das ist eine Schätzung, kein Messwert.

## 7. Checkliste für spätere Tests

**Setup (jede neue Sitzung, ca. 1 Minute):**

```bash
apt-get update -qq
apt-get install -y -qq libpango1.0-dev libcairo2-dev pkg-config python3-dev
pip install manim --break-system-packages
python3 -c "import manim; print(manim.__version__)"
```

**Render:**

```bash
manim render -r 1080,1920 --fps 30 --disable_caching -v WARNING test_scene.py WalkTest
```

**Technische Prüfung:**

```bash
ffprobe -v error -select_streams v:0 -count_frames \
  -show_entries stream=width,height,r_frame_rate,nb_read_frames,duration -of default=nw=1 \
  media/videos/test_scene/1920p30/WalkTest.mp4
```

**Visuelle Prüfung (4 Frames als Übersicht):**

```bash
ffmpeg -y -i media/videos/test_scene/1920p30/WalkTest.mp4 \
  -vf "select='eq(n,10)+eq(n,35)+eq(n,60)+eq(n,89)',scale=360:-1,tile=4x1" \
  -frames:v 1 contact.png
```

**Reihenfolge-Regeln:**

- Immer zuerst eine kurze Vorschau (3 bis 5 Sekunden), erst danach lange Szenen.
- Lange Videos Shot für Shot rendern (wegen 300 Sekunden pro Befehl) und danach mit ffmpeg zusammenfügen.
- Nach jedem Render **beide** Prüfungen laufen lassen (ffprobe und Contact Sheet).

## 8. Test 2: Offline-Stimme, Musik, Mix und Mehr-Shot-Video

**Ergebnis:** Zwei getrennt gerenderte Shots, eine Offline-Stimme und synthetisierte Musik ließen sich in der Sandbox zu einem 6-Sekunden-Video mit Ton verbinden. Bild und Ton dauern je 6,000 s. Der Klang wurde nicht angehört, nur gemessen.

### Ablauf

1. Netzwerk geprüft: GitHub und PyPI antworten, Hugging Face nicht.
2. `espeak-ng` per `apt` installiert; eine deutsche Stimme ist vorhanden.
3. Zwei Shots (`WalkTest` und `WalkTest2` mit anderer Hintergrundfarbe) getrennt gerendert und per `concat` ohne Neukodierung verbunden.
4. Stimme erzeugt, ihre Dauer bei vier Tempi gemessen und Tempo 155 gewählt.
5. Musik (Akkord-Pad und Glockenmelodie, 6 s) mit Python/numpy synthetisiert.
6. Mix mit Ducking und Lautheitsnormalisierung, danach Mux mit dem Video.
7. Prüfung per ffprobe, ebur128, Ducking-Messung und Contact Sheet.

### Messwerte

| Messung | Wert |
| --- | --- |
| Render beider Shots (zusammen) | ca. 7 s |
| Frames nach dem Zusammenfügen | 180 (6,000 s) |
| Stimme bei Tempo 135 / 145 / 155 / 165 | 6,38 / 5,97 / 5,55 / 5,27 s |
| Musikpegel unter der Stimme (RMS, 1–4 s) | −16,8 dB → −24,5 dB (ca. 7,7 dB leiser) |
| Integrierte Lautheit | −16,3 LUFS (Ziel −16) |
| True Peak | −1,3 dBFS (Ziel −1,5) |
| Endformat | H.264 1080 × 1920, 30 FPS, AAC 48 kHz Stereo |

### Fehler und Beobachtungen

**Fehler 3: Hugging Face nicht erreichbar.** Ursache: Die Netzwerk-Freigabe der Sandbox lässt die Domain nicht zu. Folge: Stimmenmodelle, die von dort geladen werden, fallen aus. Behebung: Offline-Stimme `espeak-ng` aus dem Ubuntu-Archiv, die kein Modell braucht.

**Fehler 4: Stimme länger als das Video.** Bei Tempo 135 dauerte die Stimme 6,38 s, das Video nur 6,0 s. Behebung: Dauer bei mehreren Tempi messen und das langsamste wählen, das noch passt (155 ergibt 5,55 s), dazu 0,2 s Vorlauf. Merke: Die Stimme zuerst messen und die Timeline an ihrer echten Dauer ausrichten, nicht umgekehrt.

**Beobachtung 5: True Peak leicht über dem Ziel.** Gemessen wurden −1,3 statt −1,5 dBFS, vermutlich durch die AAC-Kodierung nach der Normalisierung. Vorschlag für das nächste Mal (noch nicht getestet): Ziel auf −2,0 setzen.

### Befehle

Stimme erzeugen:

```bash
espeak-ng -v de -s 155 -p 45 -w audio/voice.wav "Text der Erzählung"
```

Shots zusammenfügen:

```bash
printf "file 'shot1.mp4'\nfile 'shot2.mp4'\n" > list.txt
ffmpeg -y -f concat -safe 0 -i list.txt -c copy video_6s.mp4
```

Mix mit Ducking, Normalisierung und Mux:

```bash
ffmpeg -y -i video_6s.mp4 -i audio/voice.wav -i audio/music.wav -filter_complex "[1:a]aresample=48000,aformat=channel_layouts=stereo,adelay=200|200,apad=whole_dur=6,asplit=2[v1][v2];[2:a]aresample=48000[m];[m][v1]sidechaincompress=threshold=0.03:ratio=8:attack=20:release=300[duck];[duck][v2]amix=inputs=2:normalize=0[mix];[mix]loudnorm=I=-16:TP=-1.5:LRA=11,aresample=48000,atrim=0:6,asetpts=PTS-STARTPTS[a]" -map 0:v -map "[a]" -c:v copy -c:a aac -b:a 192k -ar 48000 -ac 2 final_6s.mp4
```

## 10. Noch offen

| Thema | Stand |
| --- | --- |
| Klangqualität | Nicht angehört, nur gemessen; die espeak-Stimme ist vermutlich robotisch |
| Bessere Offline-Stimme | Modell-Downloads von Hugging Face sind blockiert; andere Quellen (z. B. GitHub-Releases) ungeprüft |
| Sonic Pi | Nicht getestet; die Musik kam stattdessen aus Python/numpy |
| Wortgenaue Synchronisation von Bild und Stimme | Ungetestet |
| Lange Szenen (70 s) und komplexe Figuren oder Hintergründe | Renderzeit nur hochgerechnet; Test 3 folgt |
| LaTeX / `Tex`-Objekte | Nicht installiert, für Cartoon-Videos meist nicht nötig |

## 11. Fazit

Die reine Chat-Variante ist für **einfache 2D-Szenen mit einfacher Tonspur** technisch machbar: Rendern, Zusammenfügen, Offline-Stimme, Musik-Synthese und Mix liefen in der Sandbox ohne externe Dienste. Offen sind Klangqualität, die Skalierung auf 70 Sekunden und komplexe Szenen (Test 3).

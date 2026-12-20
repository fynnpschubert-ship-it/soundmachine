# DIY Trafo-Synthesizer & Akustik-Labor

Eine interaktive Lernseite rund um einen **Sperrschwinger**: ein Tongenerator aus einem alten Printtrafo, einem Transistor, drei AAA-Batterien und einem Lautsprecher. Ganz ohne Mikrocontroller. Die Seite erklärt Schritt für Schritt, wie aus Gleichstrom ein Ton wird und was ein Ton eigentlich ist.

**Live ausprobieren:** einfach `index.html` öffnen oder die GitHub-Pages-Version nutzen.

## Die vier Stationen

1. **Bauplan & Schaltplan**: animierter Schaltplan, Teileliste zum Abhaken, Aufbauanleitung und Fehlersuche
2. **Sperrschwinger**: die vier Phasen der Schwingung (Basis öffnet, Rückkopplung, Kernsättigung, Pause)
3. **Lautsprecher**: Querschnitt mit Magnet, Schwingspule und Membran, Luftteilchen und Druckwelle, Testton und Mini-Quiz
4. **Mini-Oszilloskop**: Zeitverlauf und FFT-Spektrum über das Handy- oder Laptop-Mikrofon. Der Grundton wird per Autokorrelation erkannt, Obertöne (2f, 3f, …) sind im Spektrum markiert.

## Schaltung (Version 2)

```
Pin 6   ── +4,5 V
Pin 7   ──(+) 1 µF (−)──┬── Basis
+4,5 V  ── 2,2 kΩ ── Poti B10K ─┘
+4,5 V  ── Lautsprecher (4 Ω) ── Pin 9
Pin 10  ── Kollektor
Emitter ── Minus
```

Trafo: Weiss BV 85/317 (230 V auf 2 × 9 V). Genutzt werden nur die beiden 9-V-Wicklungen (Pin 6–7 und Pin 9–10). Transistor: NPN, z. B. BC337 oder 2N2222.

> ⚠️ **Sicherheit:** Ein Trafo arbeitet in beide Richtungen. Auf der offenen 230-V-Seite entstehen beim Betrieb Hochspannungsspitzen. Pin 1 bis 5 dick mit Isolierband abkleben, den Trafo **niemals** an die Steckdose anschließen und Kinder nur unter Aufsicht bauen lassen.

## Mikrofon & Datenschutz

Das Oszilloskop nutzt das Mikrofon über die Web-Audio-API des Browsers. Das Signal wird **nur lokal im Browser** ausgewertet. Es wird nichts aufgezeichnet, gespeichert oder übertragen. Browser erlauben den Mikrofonzugriff nur über HTTPS (z. B. GitHub Pages) oder `localhost`.

## Technik

Eine einzige HTML-Datei ohne Abhängigkeiten, Build-Schritt oder Tracking. Läuft in jedem aktuellen Browser.

## Lizenz

[MIT](LICENSE). Du darfst die Seite frei nutzen, verändern und weitergeben, z. B. im Unterricht.

Das Oszilloskop ist inspiriert von [phyphox](https://phyphox.org) der RWTH Aachen, steht aber in keiner Verbindung dazu.

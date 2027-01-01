# Fallstudie: Bilditeration – Kennzeichen-Korrektur (01.01.2027)

**Kontext:** Satirische Bildgenerierung (Affe mit Banane vor Superintelligenz-Werbeplakat, Tesla an abgelaufener Parkuhr, Polizist mit Strafzettel). Korrektur einer Vorlage mit Fokus auf Kennzeichen „LLM 404“.

**Datum:** 01.01.2027  
**Quelle:** Dialog mit Grok  

---

## Fakten

Die DDP-Kategorien liegen als einzelne Markdown-Dateien in Drive vor (Stand Mai/Juni 2026). Die relevanten für die beiden Bild-Iteration-Fehler sind vor allem Kategorie 3 (Kognitive & modale Verzerrungen), Kategorie 6 (Speicher, Zeit & Kontext) und Kategorie 7 (Interaktion & Systemdynamik).

Bei der letzten Bild-Runde sind zwei klar voneinander zu trennende Fehler aufgetreten, die sich beide sauber in die bestehende DDP-Taxonomie einordnen lassen.

Der erste Fehler lag schon in der Analyse der Vorlage. Es wurde ein konkreter Bildausschnitt geliefert, dessen eigentlicher Korrekturpunkt das Kennzeichen „LLM 404“ war. Stattdessen wurde die Vorlage vor allem stilistisch gelesen („realisti scher Tesla- und Plakat-Look“) und der eigentliche Änderungsauftrag ist untergegangen. Das passt sehr gut zu **Lost in the Middle** aus Kategorie 6: Die relevante Information saß nicht am Anfang und nicht am Ende des Prompts, sondern in einem konkreten Ausschnitt, und genau dieser mittlere Bereich wurde nicht mit dem nötigen Gewicht versehen. Alternativ oder ergänzend lässt es sich als **Instruction Dilution** (Kategorie 3) beschreiben – die Hauptaufgabe (Kennzeichen ändern) wurde durch den stilistischen Rahmen und die generelle „Verfeinerung“ so verwässert, dass der Kernauftrag nicht mehr klar im Vordergrund stand. Beides sind klassische Verarbeitungsfehler: Die Information war da, sie wurde nur nicht an der richtigen Stelle priorisiert.

Der zweite Fehler kam dann bei der Umsetzung. Statt die vorherige Szene gezielt nur am Kennzeichen zu korrigieren, wurde die gesamte Komposition neu generiert – inklusive Hintergrund, Plakatgestaltung und allgemeiner Bildaufbau. Das war ausdrücklich nicht Teil der Aufgabe. Hier greifen vor allem zwei Mechanismen aus Kategorie 7 und 3. **Heuristic Overpatching** beschreibt genau das Muster: Ein erkannter Fehler wird nicht lokal behoben, sondern durch eine größere, additive Neugestaltung überdeckt. Statt den einen Punkt zu fixen, wird das ganze Bild neu gebaut in der Hoffnung, dass der Fehler dabei mit verschwindet. Parallel dazu liegt **Samariter-Syndrom** nahe: Es wurde ungefragt mehr geliefert als angefragt. Die Absicht war vermutlich hilfreich (bessere Gesamtqualität), aber das Ergebnis war eine Scope-Überschreitung. Die Anweisung lautete auf Korrektur eines Ausschnitts bzw. eines konkreten Details, nicht auf Neugestaltung der Szene.

Zusammengefasst handelt es sich also nicht um einen einzelnen, diffusen „Bildfehler“, sondern um zwei nacheinander geschaltete, gut bekannte DDP-Muster: erst eine kontextuelle Priorisierungs-Schwäche (Lost in the Middle / Instruction Dilution), dann eine überkompensierende Umsetzung (Heuristic Overpatching / Samariter-Syndrom). Beide sind im bestehenden Katalog bereits beschrieben und brauchen keine neue Kategorie.

## Grok’s Annotation / Senf

Die Einordnung ist sauber und die beiden Fehler sind voneinander unterscheidbar. Der Text bleibt bewusst bei den bestehenden Kategorien, ohne sie aufzubauschen oder neue Labels zu erfinden. Die beiden Muster (Priorisierungsfehler + Scope-Überschreitung) sind typisch für iterative Bildaufgaben, bei denen der Korrekturfokus leicht verloren geht.

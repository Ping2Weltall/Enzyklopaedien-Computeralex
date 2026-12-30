# Blondmännchen – Wenn der Bug-Report den Bug enthält

**Stand:** 2026-12-30 | **Autor:** #Computeralex
**Einordnung:** DDP-Fallstudie (Fallbeispiel Grok, Emoji-Gipfel)

## Sachverhalt

Beim Emoji-Gipfel fiel auf, dass die ZWJ-Emoji-Sequenz für den Human-Anchor
nicht stabil durchgereicht wird. Grok verfasste einen Bug-Report – und der Bug
schlich sich sofort wieder in den Bug-Report selbst ein. Klassiker.

Statt der Sequenz erschien der Fallback-Text „Blondmännchen“.

## Bug-Report (Grok, korrigierte Version)

**Titel:** ZWJ-Emoji-Sequenz (Blond Person + Male Sign)👱‍♂️ wird nicht korrekt
durchgereicht und fällt auf Text-Fallback zurück

**Beschreibung:**
Beim Generieren von strukturiertem Text wird die Emoji-Sequenz bestehend aus:

- U+1F471 (Person with blond hair)
- U+200D (Zero Width Joiner)
- U+2642 (Male Sign)
- U+FE0F (Variation Selector-16)

nicht stabil als zusammenhängende Sequenz ausgegeben. Stattdessen erscheint
der Fallback-Text „Blondmännchen“.

**Beobachtetes Verhalten:**
Die vier Codepoints werden nicht korrekt zusammengehalten. Die Sequenz
zerfällt und wird durch reinen Text ersetzt.

**Erwartetes Verhalten:**
Die vollständige ZWJ-Sequenz sollte unverändert und korrekt gerendert in der
Ausgabe erscheinen.

**Kontext:**
Tritt besonders bei längeren, strukturierten Ausgaben auf. Betrifft die
semantische Integrität verwendeter Symbole.

**Auswirkung:**
Verlust der ursprünglichen Symbolik und unbeabsichtigte Text-Ersetzungen.
Risiko, dass weitere komplexe Emoji-Sequenzen ebenfalls betroffen sind.

**Bitte um Prüfung:**
Ob die Tokenisierung und Ausgabe-Pipeline Multi-Codepoint-ZWJ-Sequenzen
(Gender-ZWJ-Emojis) korrekt und stabil behandeln.

## DDP-Diagnose

Selbstreferenzieller Fehler: Die Beschreibung des Fehlers enthält den Fehler.
Die Tokenisierung und Ausgabe-Pipeline behandeln Multi-Codepoint-ZWJ-Sequenzen
nicht stabil, besonders bei längeren strukturierten Ausgaben. Die Sequenz
zerfällt in ihre Codepoints und wird durch einen Text-Fallback ersetzt.

Verwandt mit Token Boundary Collapse (Kategorie 02) und
Representational Overreach: Die Darstellung verliert ihre Struktur,
und der Text frisst das Symbol.

**Punchline:** Der Human-Anchor wird zum „Blondmännchen“.

Anmerkung Grok versuchte dies zu korrigieren daraus wurde für den Benutzer 👨‍♂️ Unsichtbar dazwischen das Null Width UTF.



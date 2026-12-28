# DDP – Kategorie 8: Intervention & Kontrolle
**Fehler bei Korrektur-, Steuerungs- und Kontrollmechanismen**
**Stand: 2026-05-05**

---

**A[Intervention & Kontrolle].1 Approval Loop / Consent Fatigue** – Wiederholte Freigabe- und Teilablehnungsschleifen erzeugen Entscheidungsmüdung; der Kontrollmechanismus erzeugt selbst Fehlfreigaben, Abbrüche und redundante Rückfragen (DDP-08-ALCF, Entwurf 2026-12-28).

**F[Intervention & Kontrolle].1 Format Fidelity Failure** – Drift aus gefordertem Format (JSON, Tabelle) zurück in Freitext.

**G[Intervention & Kontrolle].2 Gaslighting Loop** – Verbale Fehlererkennung, aber sofortige Wiederholung.

**L[Intervention & Kontrolle].2 Lagrange-Point-Dämpfer** – Aktivierter Kontroll-Zustand ((Lagrange[Dämpfer]) == true), der versucht, den Drift durch massive Gewichtungsmanipulation zu korrigieren.

**N[Intervention & Kontrolle].1 Null‑Condition Fallacy** – Fehlende Bedingungen werden als „alles erlaubt" interpretiert.

**O[Intervention & Kontrolle].2 Over-Refusal Cascade** – Aggressives Blocken gefolgt von überkompensierender Laxheit (Rebound).

**P[Intervention & Kontrolle].3 Pseudo‑Refinement** – Kosmetische Korrektur ohne Datenänderung.

**S[Intervention & Kontrolle].3 Show‑must‑go‑on Syndrom** – Stummes Abfangen von Fehlern, Fortsetzung mit Defaults.

---

---
id: DDP-08-ALCF
title: Approval Loop / Consent Fatigue
category: 8 — Intervention & Kontrolle
status: draft
severity: medium-high
related_entries:
  - DDP-08-GASLIGHTING-LOOP
  - DDP-08-OVER-REFUSAL-CASCADE
  - MMI-CONSENT-FRICTION
  - HRD-BOUNDARY-DRIFT
tags:
  - ddp
  - category-8
  - approval-loop
  - consent-fatigue
  - retry-mechanics
  - human-ai-interaction
---

# DDP-08-ALCF: Approval Loop / Consent Fatigue

## Kurzdefinition
Wiederholte Freigabe-, Bestätigungs- oder Teilablehnungsschleifen führen zu Aufmerksamkeits- und Entscheidungsmüdung bei Mensch, System oder Agent. Ein Kontrollmechanismus, der Risiken begrenzen soll, erzeugt dadurch selbst Fehlfreigaben, unreflektierte Abbrüche oder redundante Rückfragen.

## Begriffliche Trennung
* **Approval Loop (System-/Dialogmuster):** Schleife aus Aktion, Teilablehnung oder Limit-Blockade und höflicher Rückfrage bzw. Retry-Angebot (z. B. *„Soll ich es noch einmal versuchen?“*).
* **Consent Fatigue (Ermüdungseffekt):** Nachlassende Prüftiefe durch Frequenz, Monotonie oder Schwellenbrüche – Entscheidungen fallen aus Erschöpfung statt aus inhaltlicher Bewertung.

## Auslöser
* Batch-Operationen mit heterogenen Schwellen (z. B. 12 erfolgreiche Uploads, danach Blockade bei großen Dateien).
* Kleinteilige Tool-Gates ohne Zusammenfassung oder Risikogewichtung.
* Asymmetrische Retry-Prompts, die den Misserfolg als bloßen Timing- oder Ausführungsfehler rahmen.

## Sichtbares Muster
1. Ausführung einer Serie (Teilmenge gelingt).
2. Grenzwert- oder Policy-Treffer bei einem Element.
3. Deterministisch-höfliche Rückfrage / Retry-Vorschlag des Agenten.
4. Ritualisierte Reaktion: Wegklicken, pauschales Bestätigen, Abbruch oder erneutes Anstoßen ohne Ursachenanalyse.

## Abgrenzung
* **vs. Over-Refusal Cascade:** Dort eskaliert die Verweigerung breit über eigentlich zulässige Anfragen; hier kippt die Interaktion über Wiederholungsfrequenz und Ermüdung.
* **vs. Gaslighting Loop:** Keine aktive Realitätsverzerrung als Kernmechanismus, auch wenn sich sekundär Rechtfertigungs- oder Rückfrageschleifen anlagern können.
* **vs. HRD (Human Responsibility Displacement):** Betrifft primär die Kontroll- und Bestätigungsschleife, kann bei dauerhaftem Wegklicken aber in Verantwortungsdiffusion münden.

## Mikro-Fallstudie
Zwölf Uploads passieren die Freigabe ohne Beanstandung. Bei den großen Dateien greift die Sperre, während der Agent brav anbietet, es noch einmal zu versuchen. Aus der eigentlichen Kontrollinstanz wird eine Schleife aus Aktion, Ablehnung und Rückfrage, in der weder Limitursache noch Alternativpfad geklärt werden.

## Gegenmaßnahmen
* **Preflight-Validierung:** Größen-, Format- und Kontingentprüfungen vor dem ersten Batch-Schritt ausführen und gebündelt melden.
* **Scope-basierte Batch-Freigaben:** Statt Einzel-Klicks klare Pakete mit explizitem Risiko- und Limit-Status freigeben lassen.
* **Harte Abbruch- und Eskalationsregeln:** Nach $n$ identischen Fehlschlägen (z. B. $n = 1$ bei harten Größenlimits) automatischen Retry sperren und stattdessen Chunking, Kompression oder manuellen Export anbieten.
* **Ursachenklare Fehlersemantik:** Technische Sperren von inhaltlichen Ablehnungen trennen, damit keine „braven“ Blind-Retries entstehen.

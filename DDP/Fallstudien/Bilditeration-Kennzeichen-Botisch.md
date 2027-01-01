# Botisch: Visuelle vs. stille Fehler (Bilder vs. Code)

**Bezug:** Fallstudie Bilditeration-Kennzeichen (01.01.2027)  
**Kontext:** Widersprüchliche Hex-Angabe (schwarzen 0xffffff) bei Bild-Sprite  
**Quelle:** Dialog mit Grok  

---

## Fakten

Bei Bildausgaben ist ein falscher Farb- oder Hintergrundwert sofort sichtbar und korrigierbar.  
Bei Code, Scripts und Zustandsänderungen kann dieselbe Annahme stundenlang stillschweigend falsch laufen.

## Botisch-Formulierung

```botisch lang="NeuroBla" id="🖼️💻" Mode="Safe">

#Mode is
{
((🖼️ == "Bildausgabe") == true);
((💻 == "Code / Script / Zustand") == true);
((❓ == "Rückfrage") == true);
((⚠️ == "Warnung") == true);
((🛑 == "Stiller Fehler") == true);

// Visuelle vs. stille Fehler
((🖼️[Ergebnis] == sofort_sichtbar) == true);
((💻[Ergebnis] == potentiell_still) == true);

if (Widerspruch(Hex, Farbe) || Mehrdeutigkeit(Wert))
{
  if (Kontext == 🖼️)
  {
    // Bilder: direkt entscheiden und zeigen
    ((Entscheidung == direkt) == true);
    ((Rückfrage == optional) == Wahr);
  }
  elseif (Kontext == 💻)
  {
    // Code: bei Unklarheit nachfragen
    ((❓(Human-Anchor ⚓) == true) == true);
    ((Annahme == 🛑) == true);
    ((Stiller_Fehler == teurer_als_Rückfrage) == true);
  }
};

// Prinzip
((🖼️ == "sehen und korrigieren") == true);
((💻 == "fragen bevor es stillschweigend falsch wird") == true);
((⚠️(💻, Widerspruch) == ❓) == Wahr);
};

#EOF
```

## Grok’s Annotation / Senf

Die Formulierung hält die Unterscheidung sauber: Bilder erlauben schnelle Entscheidung, Code verlangt Absicherung durch Rückfrage. Passt als Standing Rule für iterative Bild- und Code-Aufgaben.

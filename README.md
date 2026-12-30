# Impostern

Ett svenskt partyspel för 3–15 personer på en och samma mobil. Alla får se samma hemliga ord, utom impostern.

## Så spelar ni
1. Skriv in namn, välj figurer, antal impostrar och kategorier.
2. Skicka runt mobilen. Tryck på kortet för att se ordet och tryck igen för att vända tillbaka det.
3. Säg ett ord var som har med det hemliga ordet att göra. Impostern bluffar.
4. Diskutera innan klockan (3 minuter) går ut och rösta ut en spelare.
5. Åker sista impostern ut får den gissa ordet. Gissar den rätt vinner den ändå.

Impostrarna vinner också om de blir lika många som de andra.

## Funktioner
- Sex ordkategorier och egna ord
- Valfri ledtråd till impostern
- Emojifigurer, poängställning och titlar
- Ljud, vibration (inte på iPhone) och konfetti

## Publicera
Appen är en statisk webbsida utan byggsteg. Vercel publicerar den på nytt efter varje commit.

| Fil | Innehåll |
| --- | --- |
| `index.html` | Hela spelet |
| `manifest.webmanifest` | Appens namn och ikoner |
| `sw.js` | Gör att appen fungerar utan internet efter första besöket |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Appikoner |

## Lägg till på hemskärmen
- **iPhone (Safari):** dela-knappen, sedan "Lägg till på hemskärmen"
- **Android (Chrome):** menyn ⋮, sedan "Lägg till på startskärmen" eller "Installera app"

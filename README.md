# Auto Controller Forever Compact

Inofficiell testversion 1.0.7-compact.2 för WoW Forever och Steam Deck.

## Installera med WoWDeck

1. Säkerhetskopiera befintligt Auto Controller Forever.
2. Öppna WoWDeck → Get Addons → Manual Install och välj Forever.
3. Klistra in direktlänken:

https://raw.githubusercontent.com/jonasmaki/AutoControllerForever-Compact/main/AutoControllerForever-1.0.7-compact.2.zip

4. Bekräfta ersättning av det befintliga addonet om du får frågan.
5. Om addonet redan är aktiverat, prova `/reload`. Starta om WoW om ändringen inte laddas.
6. Aktivera spelets Compact Action Bar och `/acf → Button Sets → Compact Button Sets`.

Endast aktivt extrataset visas. Dina befintliga knappbindningar behålls.

## Ändring i compact.2

Kompaktvisningen följer nu det säkra state-focus-värdet i stället för en separat cache av tangenttryckningar. Detta åtgärdar en möjlig orsak till överlappande grundbar vid R4 → R5 (Ctrl + NumPad*). Nya regressionstester täcker båda tryckordningarna och båda släppordningarna.

## Teststatus

Lua 5.1-kompilering och simulerade tester passerar. Compact.1 har testats i spelet av användaren, som rapporterade överlappning vid R4 → R5. **Korrigeringen i compact.2 är ännu inte verifierad i spelet.** Kontrollera särskilt controllerinput och växling under strid. Svenska instruktioner, källkod, patch och testskript ingår i ZIP-filen.

## Ursprung och licens

Baserat på [Auto Controller Forever 1.0.7 av Mophead](https://www.curseforge.com/wow/addons/auto-controller-forever/files/10092230). [Originalets MIT-licens](https://www.curseforge.com/wow/addons/auto-controller-forever/license) medföljer arkivet. Detta är en fristående modifiering, inte en officiell release från originalförfattaren.

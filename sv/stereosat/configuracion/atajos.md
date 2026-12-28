# Kortkommandon
<!-- id: stereosat.config.atajos -->
<!-- origen: 8a6b63d0aeb45b503410dc0ae3f048ebb8b1d45a -->

I avsnittet ”Kortkommandon” tilldelar du tangenter till kommandon. Ett kortkommando kan vara en
tangentkombination, som Ctrl+K, eller två kombinationer i följd, som Ctrl+K och sedan Ctrl+L.
Standardkortkommandona finns i tabellen för [kommandorutan](../cuadro-de-comandos.md).

![Avsnittet ”Kortkommandon” med fälten för att tilldela en tangentkombination och kommandotabellen](../../images/stereosat-atajos.png)

Tabellen visar ”Kommando”, ”Kommandonamn”, ”Kortkommando”, ”Standard” och ”Anmärkning”. Anmärkningen anger
om standardkortkommandot inte används eftersom samma tangentkombination används av ett annat kommando.
”Sök efter kommando, kommandonamn eller tangenter” filtrerar tabellen.

## Tilldela ett kortkommando

1. Klicka i rutan ”Tangentkombination” och tryck på tangenterna. För ett kortkommando med två steg trycker
   du sedan på den andra tangentkombinationen.
2. Välj kommandot under ”Kommando”.
3. Klicka på ”Tilldela”.
4. Om tangenterna redan tillhör ett annat kommando bekräftar du i ”Ersätta kortkommandot?” med ”Ersätt”.

Knappen ”Rensa tangentkombinationen” tömmer rutan.

## Knappar på varje rad

| Knapp | Åtgärd |
|---|---|
| ”Välj det här kommandot för att registrera ett kortkommando” | För över kommandot till fältet ”Kommando” |
| ”Ta bort kortkommandot” | Tar bort det kortkommandot från kommandot |
| ”Återställ kommandots kortkommandon till dess standardkortkommando” | Återställer standardkortkommandot |

Ändringarna gäller utan att du behöver starta om StereoSat.

## Särskilda tangenter

- F1 är standardkortkommandot för kommandot `help`, som öppnar hjälpen. Du kan tilldela kommandot `help` ett annat kortkommando eller ta bort dess kortkommando.
- Esc utan Ctrl eller Alt kan inte vara det andra steget i ett kortkommando, eftersom det avbryter väntan på det andra steget.
- Det första steget i ett kortkommando med två steg kan inte samtidigt vara ett kortkommando med ett steg.
- Vissa tangenter utan Ctrl eller Alt används för att navigera i menyfliksområdet med tangentbordet.
  Om du tilldelar dem till kommandon tar menyfliksområdet inte längre emot dem.

Kortkommandona fungerar inte medan du skriver i ett textfält eller när en dialogruta eller meny är öppen.
Kortkommandot för `help` fungerar även då, om det är en funktionstangent (F1 till F24) eller en kombination
med Ctrl eller Alt som inte används för textredigering. Kombinationer som används för textredigering,
som Ctrl+C, är undantagna.

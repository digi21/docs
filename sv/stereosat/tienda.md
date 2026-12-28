# Butik
<!-- id: stereosat.panel.store -->
<!-- origen: 3777dac5bb9f20df624ed72d44c6a1c2042d0131 -->

Panelen ”Butik” installerar [tillägg](extensiones/README.md) från stereosat.xyz som ger StereoSat fler
funktioner. Som standard är panelen dold vid fönstrets högra kant. Öppna den med fliken ”Butik” eller med
kommandot `store` i [kommandorutan](cuadro-de-comandos.md). En internetanslutning krävs.

![Panelen ”Butik” med listan över tillägg och informationen om ett av dem](../images/stereosat-tienda.png)

## Listan och informationen

Listan är uppdelad i ”Installerade” och ”Tillgängliga”. När du väljer ett tillägg visas information om det med
flikarna ”Information”, ”Instruktioner” och ”Nyheter”.

| Kontroll | Åtgärd |
|---|---|
| ”Sök tillägg” | Filtrerar listan |
| ”Sök med en åtkomstkod” | Visar ett dolt tillägg med hjälp av koden på 20 bokstäver och siffror, eller länken, som utvecklaren har skickat till dig |
| ”Uppdatera katalogen” | Hämtar listan igen |
| ”Avbryt den pågående åtgärden” | Stoppar hämtningen eller installationen |
| ”Stäng informationen” | Återgår till listan |
| ”Visa sidan på stereosat.xyz” | Öppnar tilläggets sida i webbläsaren |

## Installera ett tillägg

1. Välj tillägget.
2. Tryck på ”Installera”.
3. Bekräfta i dialogrutan ”Installera …”. Tillägget kör kod på din dator med samma behörigheter som
   StereoSat; Digi21 granskar varje version innan den publiceras.
4. Stäng StereoSat och öppna det igen. Tilläggen läses in vid start.

Tilläggen installeras i `%LOCALAPPDATA%\StereoSat\extensions`.

## Licens och provperiod

Ett tillägg som kostar pengar kräver att en licens för tilläggets modul är aktiverad på datorn
(se [”Licenser”](configuracion/licencias.md)). Vissa erbjuder en kostnadsfri provperiod under ett visst antal
dagar.

1. Välj tillägget.
2. Tryck på ”Begär en provperiod”.
3. Om dialogrutan ”Den här datorn är inte aktiverad” visas fortsätter du: StereoSat öppnar registreringssidan i
   webbläsaren och visar koden under ”Licenser”. Godkänn registreringen. StereoSat begär
   provperioden igen.
4. Installera tillägget om det inte är installerat. Starta om StereoSat.

Varje konto och varje dator kan bara ha en provperiod per modul.

Om du kör ett kommando från ett tillägg som kostar pengar utan att ha en licens för tillägget visar StereoSat
”Licens krävs” med knappen ”Öppna butiken”.

## Uppdatera och avinstallera

StereoSat söker efter nya versioner och visar ett meddelande ovanpå bilden med knappen ”Öppna butiken”.
Uppdatera genom att trycka på ”Installera version …” och starta om StereoSat. Ta bort ett tillägg genom att trycka på
”Avinstallera”.

Betaversioner (testversioner) installeras med ”Installera betaversion …”. Tryck på ”Återgå till stabil version …”
för att ersätta tilläggets installerade betaversion med den stabila versionen.

## Vanliga meddelanden

| Meddelande | Åtgärd |
|---|---|
| ”Butikens katalog eller listan över tillbakadragna versioner kunde inte hämtas från stereosat.xyz.” | Kontrollera anslutningen och tryck på ”Uppdatera katalogen” |
| ”Kräver StereoSat … eller senare” | Tryck på ”Uppdatera StereoSat i Microsoft Store” |
| ”Det hämtade paketet stämmer inte överens med det signerade manifestet; det har inte installerats.” | Installera tillägget igen |
| ”Version … publicerades efter att supporten för din licens upphörde (…)” | Förnya supporten eller köp en ny licens |
| ”Licensen är aktiverad. Starta om StereoSat för att läsa in tillägget.” | Starta om StereoSat |

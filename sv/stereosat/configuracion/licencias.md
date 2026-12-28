# Licenser
<!-- id: stereosat.config.licencias -->
<!-- origen: 95cebaae8dd59b156606f3d17aec65c6724bef8e -->

I avsnittet ”Licenser” registrerar du den här datorn på ditt konto på stereosat.xyz och ser vilka
licensierade moduler den har. [Tillägg](../extensiones/README.md) som kostar pengar kräver en licens på
datorn. StereoSat utan sådana tillägg behöver ingen licens.

## Registrera datorn

1. Klicka på ”Aktivera den här datorn” (eller ”Aktivera licenser på den här datorn” om en behörighet redan finns sparad).
2. Ange koden som visas i avsnittet på sidan i webbläsaren och godkänn registreringen. Om sidan inte
   öppnas klickar du på ”Öppna registreringssidan”.

Knappen ”Avbryt registreringen” avbryter väntan på att registreringen ska godkännas på stereosat.xyz.
Behörigheten kopplas till en nyckel på den här datorn, som skyddas av en betrodd plattformsmodul
(TPM, ett säkerhetschip) eller, om en sådan saknas, av Windows.

## Använda licenserna

StereoSat förnyar behörigheten automatiskt när mindre än en tredjedel av giltighetstiden återstår.
Datorn behöver ansluta till stereosat.xyz före det datum som visas i avsnittet.

| Knapp | Åtgärd |
|---|---|
| ”Förnya behörigheten att använda programvaran” | Förnyar nu, till exempel efter att du har köpt en licens |
| ”Mina licenser på stereosat.xyz” | Öppnar dina licenser i webbläsaren |

Listan ”Licensierade moduler på den här datorn” visar för varje modul typen (köp, hyra eller
provlicens), hur länge den får användas (”användning tillåten före …”) och till vilket
publiceringsdatum nya versioner omfattas (”versioner publicerade senast …”). När du har aktiverat en
licens startar du om StereoSat för att läsa in tillägget.

## Meddelanden

| Meddelande | Vad du ska göra |
|---|---|
| ”Ingen behörighet att använda programvaran är sparad på den här datorn; registrera datorn på stereosat.xyz.” | Registrera datorn |
| ”Datorn måste ansluta till stereosat.xyz för att förnya sin behörighet att använda programvaran.” | Anslut datorn till internet och klicka på ”Förnya behörigheten att använda programvaran” |
| ”Registreringen nekades på stereosat.xyz.” eller ”Koden upphörde att gälla innan registreringen godkändes.” | Registrera datorn igen |
| ”Behörigheten att använda programvaran kunde inte förnyas via stereosat.xyz. …” | StereoSat försöker automatiskt förnya behörigheten igen; klicka på ”Förnya behörigheten att använda programvaran” för att försöka nu |
| ”Windows kunde inte skapa eller öppna datorns nyckel, så datorn kan inte använda licenser.” | Skriv till soporte@digi21.net |

Behörigheten sparas i `%LOCALAPPDATA%\StereoSat\argos`.

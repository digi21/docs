# Tillägg
<!-- id: stereosat.extensions -->
<!-- origen: 1d457b9cb69fef7b92fab8007bcf8fb474150bf1 -->

Ett tillägg ger StereoSat fler funktioner. Du installerar dem från [Butiken](../tienda.md).
Digi21:s tre tillägg kostar pengar, kräver en licens och har en provperiod på 7 dagar. Varje tillägg
skapar en egen flik i menyfliksområdet.

| Tillägg | Vad det beräknar | Flik | Sida |
|---|---|---|---|
| DSM och tätt punktmoln | En digital ytmodell (DSM, ett rutnät med höjder) och ett punktmoln av terrängen som de två bilderna täcker | ”DSM” | [DSM och tätt punktmoln](mds-y-nube-densa.md) |
| Ortofoto | En bild som har korrigerats för perspektiv och terrängens höjdskillnader och kan läggas ovanpå en karta | ”Ortofoto” | [Ortofoto](ortofoto.md) |
| Blockutjämning av RPC | Korrigeringar av de två bildernas rationella polynomkoefficienter (RPC) utifrån uppmätta punkter | ”Utjämning” | [Blockutjämning av RPC](ajuste-en-bloque-de-rpc.md) |

Alla tre kräver ett öppet stereopar med RPC.

## Installera ett tillägg

1. Öppna [Butiken](../tienda.md).
2. Välj tillägget och klicka på ”Installera”.
3. Klicka på ”Begär en provperiod” eller aktivera licensen som du har köpt (se
   [”Licenser”](../configuracion/licencias.md)).
4. Stäng StereoSat och öppna det igen.

Tilläggets flik visas i menyfliksområdet. Om du kör dess kommando utan licens visar StereoSat
”Licens krävs”.

## Välja tillägg

- Använd DSM och tätt punktmoln för att beräkna en digital ytmodell eller ett punktmoln från stereoparet.
- Använd Ortofoto för att skapa en bild som kan läggas ovanpå en karta. Tillägget Ortofoto kan använda den digitala ytmodell som DSM och tätt punktmoln beräknar.
- Använd Blockutjämning av RPC för att korrigera bildernas position med stödpunkter innan du beräknar
  den digitala ytmodellen eller ortofotot.

Tilläggen gör beräkningarna med de korrigeringar som utjämningen sparar i filerna `.digi3d_rpcba`.

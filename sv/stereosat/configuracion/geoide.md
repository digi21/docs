# Geoid
<!-- id: stereosat.config.geoide -->
<!-- origen: ebfa9fe30ee4deac9aa8f35966d7bab543707498 -->

I avsnittet ”Geoid” hämtar du geoidmodellen i rutnät för EGM2008. Geoiden är referensytan för
ortometriska höjder (de som används på kartor), och EGM2008 är jordens gravitationsmodell från 2008 från
National Geospatial-Intelligence Agency (NGA). Rutnätet har upplösningen 1 bågminut och tar upp 933 MB
(1 MB = 1 000 000 byte). Det ingår inte i StereoSat.

Rutnätet behövs för att:

- visa markörens EGM2008-höjd (se [”Koordinater”](coordenadas.md));
- använda en [digital ytmodell](../modelos-digitales-de-superficies.md) (DSM) med EGM2008-höjder;
- ange EGM2008-höjder i ”Gå till koordinater” och i punktfilen för blockutjämning av RPC
  (rationella polynomkoefficienter).

## Hämta

1. Klicka på ”Hämta”.
2. Bekräfta i ”Hämta geoidmodellen i rutnät för EGM2008?”.
3. Följ förloppet i det här avsnittet eller under [Bakgrundsaktiviteter](../tareas-en-segundo-plano.md).
   Klicka på ”Avbryt” för att stoppa hämtningen.

Statusen ändras från ”Inte hämtad” till ”Hämtad (…)”. Rutnätet sparas i
`%LOCALAPPDATA%\StereoSat\Mallas`.

## Ta bort

1. Klicka på ”Ta bort”.
2. Bekräfta i ”Ta bort geoidmodellen i rutnät för EGM2008?”. StereoSat slutar visa EGM2008-höjder.

## Fel

| Meddelande | Vad du ska göra |
|---|---|
| ”Hämtningen misslyckades: …” | Kontrollera anslutningen och det lediga utrymmet och hämta igen |
| ”den hämtade filen har inte den förväntade storleken. Hämta den igen.” | Hämta igen |
| ”servern har inte skickat några data på 60 sekunder. Försök hämta igen.” | Försök igen senare |
| ”Rutnätet kunde inte tas bort: …” | Åtgärda orsaken som meddelandet anger, till exempel en fil som används, och försök ta bort rutnätet igen |

# Bakgrundsaktiviteter
<!-- id: stereosat.panel.background-tasks -->
<!-- origen: 74d47b9eb450f49b06c77857d9204cb3db94093f -->

Panelen ”Bakgrundsaktiviteter” under bilden visar de långvariga arbeten som StereoSat utför
medan du fortsätter att använda programmet:

- konvertering av JPEG 2000-bilder och DIMAP-produkter (ett leveransformat för satellitbilder) till COG
  (Cloud Optimized GeoTIFF);
- hämtning av geoidmodellen i rutnät för EGM2008 (skillnaden mellan höjder över ellipsoiden och höjder över
  geoiden);
- tilläggens beräkningar: DSM (digital ytmodell), punktmoln och ortofoto.

![Panelen ”Bakgrundsaktiviteter” med en slutförd aktivitet, en misslyckad aktivitet och en pågående aktivitet](../images/stereosat-tareas.png)

När det inte finns några aktiviteter visar panelen ”Inga bakgrundsaktiviteter”. Panelen påkallar din uppmärksamhet när en
aktivitet startar.

## Innehållet i en rad

Varje aktivitet har ett namn, en status, en förloppsindikator och en knapp.

| Status | Betydelse |
|---|---|
| Text om den aktuella fasen, till exempel ”Skriver COG-filen” | Aktiviteten pågår |
| ”Avbryter…” | Du har tryckt på avbrytknappen |
| ”Aktiviteten är slutförd” | Aktiviteten har slutförts utan fel |
| ”Avbruten” | Aktiviteten har avbrutits |
| ”Misslyckades: …” | Aktiviteten har misslyckats; texten anger orsaken |

## Avbryta eller ta bort en aktivitet

1. Tryck på ”Avbryt” för en pågående aktivitet för att stoppa den. StereoSat tar bort de
   tillfälliga filerna.
2. Tryck på ”Ta bort” för en avslutad aktivitet för att ta bort dess rad.
3. Tryck på ”Ta bort slutförda aktiviteter” för att ta bort alla rader för aktiviteter som inte pågår.

StereoSat tar inte bort några rader automatiskt. Om en begäran om att avbryta tas emot medan aktiviteten skriver
målfilerna kan skrivningen fortsätta; i så fall slutförs aktiviteten och
målfilerna skrivs.

## Stänga StereoSat med pågående aktiviteter

StereoSat visar dialogrutan ”Stäng StereoSat?” med antalet pågående aktiviteter.

1. Tryck på ”Håll StereoSat öppet” för att fortsätta arbeta. Det är standardalternativet.
2. Tryck på ”Avbryt aktiviteter och stäng” för att stoppa dem. StereoSat väntar i upp till 30 sekunder på att de ska avslutas
   och visar ”Avbryter bakgrundsaktiviteterna innan StereoSat stängs…”.

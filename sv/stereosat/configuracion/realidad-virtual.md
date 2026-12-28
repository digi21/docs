# Virtuell verklighet
<!-- id: stereosat.config.realidad-virtual -->
<!-- origen: 60665b3851d25e215210bf7b1a94d76c97ac4ae3 -->

I avsnittet ”Virtuell verklighet” ställer du in fönstret som kommandot [”VR-fönster”](../pestana-inicio/vision-estereoscopica.md)
visar i ditt VR-headset (VR, virtuell verklighet). Fönstret är plant och har en fast plats i rummet.

| Alternativ | Intervall | Standard | Effekt |
|---|---|---|---|
| ”Fönsterbredd (m)” | Från 0,3 till 3 meter, inklusive gränserna | 1 | Fönstrets bredd; höjden är 9/16 av bredden |
| ”Avstånd (m)” | Från 0,5 till 5 meter, inklusive gränserna | 1,2 | Avståndet från ditt huvud till fönstrets mitt när du centrerar det |
| ”Genomsiktsläge” | På eller av | På | Visar rummet runt fönstret |

”Genomsiktsläge” (att se den verkliga omgivningen genom headsetet) fungerar om headsetet och dess
OpenXR-körmiljö (Khronos standard för virtuell verklighet) stöder det. Om det senast använda headsetet saknar
stöd för detta anges det i alternativets beskrivning. Ett Meta Quest-headset som är anslutet med Link erbjuder
inte genomsiktsläge i StereoSat.

Ändringarna gäller även under en pågående session. Använd ”Centrera VR-fönstret igen” för att placera
fönstret framför huvudet igen.

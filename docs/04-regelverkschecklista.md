# Regelverkschecklista för CityBike

## GDPR

### G1 Radering av kundens uppgifter
Gäller: Ja
Skäl: Art. 17, kunden har rätt att få uppgifterna raderade. Bygger på avvikelse A3 (R3), där kontot bara sätts till Inactive.
Ansvarig: Backend-utvecklare
Verifieras med: Nivå integration, testtyp funktionell
Bevis: Testrapport från CI som visar att inga rader med testkundens uppgifter finns kvar i Users, PaymentMethods och GpsPoints efter kontoavslut, med API-version och datum.

### G2 Registrering utan personnummer
Gäller: Ja
Skäl: Art. 5.1 c och dataskyddslagen 3 kap. 10 §, personnummer är inte nödvändigt för ålderskontroll eller betalning. Bygger på avvikelse A1 (R1).
Ansvarig: Frontend-utvecklare och backend-utvecklare
Verifieras med: Nivå system, testtyp funktionell
Bevis: Körningslogg från ett automatiserat systemtest där en kund registrerar sig med födelsedatum och utan personnummer, med appversion och datum.

### G3 Behörighet till personnummer
Gäller: Ja
Skäl: Art. 25 och Art. 5.1 f, kundtjänst ska bara se de uppgifter som behövs för ärendet. Bygger på avvikelse A5 (R4).
Ansvarig: Backend-utvecklare
Verifieras med: Nivå integration, testtyp funktionell
Bevis: Testrapport från CI som visar att svaret till kundtjänstrollen saknar fältet Personnummer, med API-version och datum.

### G4 Gallring av positionsdata
Gäller: Ja
Skäl: Art. 5.1 e, positioner får inte sparas längre än nödvändigt. Bygger på avvikelse A2 (R2).
Ansvarig: Backend-utvecklare
Verifieras med: Nivå integration, testtyp funktionell
Bevis: Testrapport som visar att positioner äldre än 30 dagar raderas och nyare finns kvar, samt driftlogg från gallringsjobbet i produktion.

### G5 Säker lagring av lösenord
Gäller: Ja
Skäl: Art. 32, lösenord måste skyddas med lämpliga tekniska åtgärder. Bygger på avvikelse A12 (R11), där SHA-256 utan salt används.
Ansvarig: Backend-utvecklare
Verifieras med: Nivå enhet, testtyp icke-funktionell
Bevis: Testrapport som visar att samma lösenord ger olika hash för två användare, med programversion och vilken hashalgoritm som används.

### G6 Inga personuppgifter i loggar
Gäller: Ja
Skäl: Art. 5.1 c, Art. 5.1 e och Art. 32, loggar för felsökning ska inte innehålla personnummer eller lösenord. Bygger på avvikelse A6 (R5).
Ansvarig: Backend-utvecklare
Verifieras med: Nivå integration, testtyp icke-funktionell
Bevis: Testrapport som visar att loggfilen efter ett registreringsanrop saknar personnummer och lösenord, med API-version och datum.

## CE och produktkrav

### C1 Maskindirektivet 2006/42/EG och maskinförordningen (EU) 2023/1230
Gäller: Ja
Skäl: Cykeln är en elcykel med högst 250 W och motorstöd som upphör vid 25 km/h (avsnitt 7), och sådana elcyklar omfattas av maskindirektivet. Maskinförordningen ersätter direktivet från den 20 januari 2027. Det är cykelns tillverkare som CE-märker cykeln, men om CityBike bygger in sin egen styrenhet kan det räknas som en väsentlig ändring som gör CityBike ansvarig. Det bör avgöras av en jurist eller ett anmält organ.
Ansvarig: Ledningen (produktansvarig)
Verifieras med: Nivå acceptans, testtyp icke-funktionell
Bevis: Cykeltillverkarens EU-försäkran om överensstämmelse, samt jurists bedömning av om monteringen av styrenheten är en väsentlig ändring.

### C2 Standarden EN 15194 för elcyklar
Gäller: Ja
Skäl: EN 15194 är den harmoniserade standarden för elcyklar med högst 250 W och 25 km/h, och följer cykeln standarden förutsätts den uppfylla maskindirektivet. Standarden är frivillig men det vanliga sättet att visa överensstämmelse.
Ansvarig: Ledningen (krav på cykelleverantören)
Verifieras med: Nivå system, testtyp icke-funktionell
Bevis: Provningsrapport enligt EN 15194 från cykeltillverkaren eller ett provningslaboratorium.

### C3 Radioutrustningsdirektivet 2014/53/EU
Gäller: Ja
Skäl: Styrenheten har ett LTE-M-modem och en GPS-mottagare och är därför radioutrustning. CityBike släpper ut den under eget varumärke och är tillverkare (avsnitt 3 och 7). Direktivet omfattar säkerhet, elektromagnetisk kompatibilitet och radiospektrum, och sedan augusti 2025 också cybersäkerhet för uppkopplad radioutrustning enligt förordning (EU) 2022/30.
Ansvarig: Ledningen och firmware-utvecklare
Verifieras med: Nivå system, testtyp icke-funktionell
Bevis: Provningsrapporter från ett provningslaboratorium för radio, EMC och elsäkerhet, EU-försäkran om överensstämmelse och teknisk dokumentation för styrenheten.

### C4 Standarden EN 50604-1 och batteriförordningen (EU) 2023/1542
Gäller: Ja
Skäl: Batteriet är ett batteri för lätta transportmedel enligt batteriförordningen, som kräver CE-märkning, och EN 50604-1 anger säkerhetskrav för litiumbatterier i lätta elfordon. Batteriets tillverkare ansvarar för märkningen, men CityBikes styrenhet mäter batteriets temperatur och ska bryta laddningen över 60 °C (K8), så CityBike måste visa att den funktionen fungerar.
Ansvarig: Firmware-utvecklare och ledningen (krav på batterileverantören)
Verifieras med: Nivå system, testtyp icke-funktionell
Bevis: Batteritillverkarens EU-försäkran och provningsrapport enligt EN 50604-1, samt CityBikes egen testrapport för temperaturskyddet (spårbarhet K1).

### C5 Elektromagnetisk kompatibilitet
Gäller: Ja
Skäl: För styrenheten täcks kraven på elektromagnetisk kompatibilitet av radioutrustningsdirektivet (C3), så EMC-direktivet 2014/30/EU gäller inte separat för den. För cykeln som helhet gäller kraven via EMC-direktivet och provningen i EN 15194. Styrenheten får inte störa cykelns motorstyrning och tvärtom.
Ansvarig: Firmware-utvecklare och ledningen
Verifieras med: Nivå system, testtyp icke-funktionell
Bevis: EMC-provningsrapport för styrenheten (del av C3) och för den kompletta cykeln med monterad styrenhet.

## Cyber Resilience Act

### CRA1 Förteckning över komponenter (SBOM)
Gäller: Ja
Skäl: Styrenheten är en produkt med digitala element som CityBike släpper ut under eget varumärke, och CRA (EU) 2024/2847 bilaga I del II kräver att tillverkaren dokumenterar komponenterna i en SBOM. Huvudkraven gäller från den 11 december 2027.
Ansvarig: Firmware-utvecklare
Verifieras med: Nivå system, testtyp icke-funktionell
Bevis: SBOM i maskinläsbart format som genereras vid varje bygge och sparas tillsammans med firmwareversionen.

### CRA2 Säkerhetsuppdateringar av firmware
Gäller: Ja
Skäl: CRA kräver att sårbarheter åtgärdas med säkerhetsuppdateringar under produktens supportperiod och att uppdateringarna distribueras säkert. Firmware uppdateras trådlöst (avsnitt 7), så uppdateringarna måste vara signerade så att styrenheten bara installerar firmware från CityBike.
Ansvarig: Firmware-utvecklare
Verifieras med: Nivå system, testtyp icke-funktionell
Bevis: Testrapport från testriggen som visar att en signerad uppdatering installeras på 20 styrenheter och att en osignerad uppdatering avvisas, med firmwareversioner.

### CRA3 Hantering av sårbarhetsrapporter
Gäller: Ja
Skäl: CRA kräver en rutin för att ta emot och hantera sårbarhetsrapporter, och sedan den 11 september 2026 ska aktivt utnyttjade sårbarheter rapporteras till CSIRT och ENISA inom 24 timmar. Rutin R11 är ett exempel: SHA-256 utan salt i API:et, som är den fjärrtjänst styrenheten behöver för att fungera, är en känd svaghet som ska registreras, åtgärdas (G5) och dokumenteras enligt rutinen.
Ansvarig: Ledningen och backend-utvecklare
Verifieras med: Nivå acceptans, testtyp icke-funktionell
Bevis: Publicerad kontaktadress för sårbarhetsrapporter, dokumenterad rutin samt ärendelogg där R11 är registrerad, åtgärdad och stängd.

## Spårbarhet

### K1 Batteriet får inte överstiga 60 °C vid laddning
Källa: C4 (och K8 i docs/01-kvalitetsanalys.md)
Testfall: Montera en styrenhet med den firmware som ska testas på en cykel i testriggen och starta laddning. Värm batteriet stegvis med en värmekälla och mät temperaturen med en kalibrerad referenstermometer bredvid styrenhetens sensor. Notera när referenstermometern visar 60 °C, när laddningen bryts och när larmet syns i adminpanelen (S2). Kravet är uppfyllt om laddningen bryts inom 5 sekunder och larmet visas inom 60 sekunder. Upprepa 20 gånger.
Nivå och testtyp: System, icke-funktionell (säkerhet)
Resultat som ska sparas: Firmwareversion, styrenhetens och batteriets serienummer, referenstermometerns id och kalibreringsdatum, uppmätta temperaturer och tidsstämplar för varje försök, antal godkända av 20, testarens namn och datum.
Teknisk dokumentation: Testrapport som PDF i styrenhetens tekniska dokumentation för CE-märkningen, versionshanterad tillsammans med firmwareversionen och sparad i minst 10 år efter att produkten släppts ut på marknaden.

### K2 Kundtjänst kan inte se personnummer
Källa: G3
Testfall: Starta API:et i en testserver med en testdatabas som innehåller en kund med personnummer. Logga in med ett testkonto som har rollen kundtjänst och anropa endpointen som hämtar kunden. Kontrollera att svaret inte innehåller fältet Personnummer. Gör samma anrop utan inloggning och kontrollera att svaret blir 401.
Nivå och testtyp: Integration, funktionell
Resultat som ska sparas: API-version och commit-hash, testets namn, vilken roll som användes, svarets statuskod och fält, resultat godkänt eller underkänt samt datum för körningen.
Teknisk dokumentation: Testrapport från CI-pipelinen som sparas som artefakt kopplad till releasen och länkas från förteckningen över behandlingar, som bevis enligt Art. 5.2.

## Kontrollfrågor

1. CityBike släpper ut styrenheten på marknaden under eget varumärke och äger firmwaren (avsnitt 3 och 7). Enligt EU:s produktregler är den som saluför en produkt under eget namn eller varumärke tillverkare, oavsett vem som har byggt den. Underleverantören är bara kontraktstillverkare.
2. Varje ny firmwareversion måste regressionstestas, och CityBike måste bedöma om ändringen påverkar radio, säkerhetsfunktioner som temperaturskyddet eller cybersäkerheten. Testresultat för den gamla versionen gäller inte automatiskt för den nya, så teknisk dokumentation och SBOM behöver uppdateras. Vid större ändringar kan en ny bedömning av överensstämmelse krävas.
3. Fältet Resultat som ska sparas, eftersom det knyter resultatet till exakt vilken firmwareversion, vilka enheter och vilka kalibrerade instrument som användes och när. Då kan en inspektör flera år senare se vad som faktiskt testades och upprepa testet.
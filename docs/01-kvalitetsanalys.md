# Kvalitetsanalys CityBike

## 1. Observationer och egenskaper

### K1
Egenskap: Performance efficiency
Delegenskap: Time behaviour
Motivering: Kartan är för långsam under belastning (9 sekunder för 300 användare).

### K2
Egenskap: Functional suitability
Delegenskap: Functional correctness
Motivering: Systemet ger fel resultat när kunden debiteras två gånger för samma resa; Reliability berörs också eftersom felet uppstår vid dålig täckning, men det som skadas mest är att beloppet blir fel.

### K3
Egenskap: Reliability
Delegenskap: Fault tolerance
Motivering: Resan ska fortsätta och positionerna levereras i efterhand trots att styrenheten tappar mobiltäckningen.

### K4
Egenskap: Interaction capability
Delegenskap: Learnability
Motivering: Nya kunder lär sig inte själva hur resan avslutas, vilket syns i 40 samtal per vecka till kundtjänst.

### K5
Egenskap: Security
Delegenskap: Confidentiality
Motivering: En inloggad kund kommer åt en annan kunds resa genom att byta id i adressen, alltså saknas behörighetskontroll per objekt.

### K6
Egenskap: Maintainability
Delegenskap: Modularity
Motivering: Prisberäkningen är ihopkopplad med bokningsflödet i samma klass, så en ändring av priset riskerar att påverka bokningen.

### K7
Egenskap: Flexibility
Delegenskap: Adaptability
Motivering: Adminpanelen kan inte anpassas till teknikernas surfplattor; Interaction capability berörs också eftersom knapparna är för små, men grundfelet är att gränssnittet inte fungerar i en annan hårdvarumiljö.

### K8
Egenskap: Safety
Delegenskap: Fail safe
Motivering: Systemet måste gå till ett säkert läge genom att bryta laddningen över 60 grader, annars finns risk för brand i batteriet.

### K9
Egenskap: Compatibility
Delegenskap: Interoperability
Motivering: API:et måste kunna utbyta data med två generationer styrenheter som använder olika dataformat.

### K10
Egenskap: Flexibility
Delegenskap: Adaptability
Motivering: Systemet kan inte anpassas till en ny stad utan kodändringar på tolv ställen eftersom namn, priser och zoner är hårdkodade; Maintainability berörs också.

## 2. De fyra viktigaste egenskaperna för CityBike

1. Security: om den brister kan obehöriga se personnummer, resor och positioner, se K5 samt R4 och R11 i avsnitt 6, vilket kan leda till sanktionsavgift enligt GDPR och skadestånd till kunderna.
2. Safety: om den brister kan ett överhettat batteri börja brinna i en cykel med en kund på eller i ett laddställ, se K8 och avsnitt 7, och CityBike bär ansvaret som tillverkare av styrenheten.
3. Reliability: om den brister kan cyklar inte låsas upp eller resor inte avslutas när mobilnätet sviktar, se K3 och kundresan i avsnitt 4 steg 3 till 5, vilket stoppar hela verksamheten med 4 000 resor per dygn.
4. Functional suitability: om den brister debiteras kunder fel belopp, se K2 och prisreglerna P1 till P3 i avsnitt 2, vilket ger återbetalningar, mer arbete för kundtjänst och förlorat förtroende.

## 3. Mätbara krav

### Krav 1: Security
Krav: En inloggad kund som begär en resa som tillhör en annan kund får svaret 403 eller 404 i 100 procent av anropen, testat med minst 50 olika resa-id.
Mått: andel otillåtna anrop mot /trips/{id} som nekas
Gränsvärde: 100 procent nekade, 0 läckta resor
Mätmetod: automatiserat integrationstest mot API:et i en testserver med två testkonton
Hänvisning: K5, avsnitt 5 (Trips) och R4 i avsnitt 6

### Krav 2: Safety
Krav: När batteritemperaturen överstiger 60 °C bryter styrenheten laddningen inom 5 sekunder och ett larm når teknikerna inom 60 sekunder.
Mått: tid från uppmätt temperatur över 60 °C till bruten laddning, och till mottaget larm
Gränsvärde: 5 sekunder respektive 60 sekunder, i 20 av 20 försök
Mätmetod: test i testrigg där temperatursensorn värms eller simuleras över 60 °C, 20 upprepningar med loggade tidsstämplar
Hänvisning: K8, avsnitt 7

### Krav 3: Reliability
Krav: Efter ett avbrott i mobiltäckningen på upp till 10 minuter under en resa levereras 100 procent av positionerna från avbrottet till API:et inom 2 minuter efter återanslutning.
Mått: antal mottagna rader i GpsPoints jämfört med antal registrerade positioner (4 per minut)
Gränsvärde: 100 procent levererade, inom 2 minuter
Mätmetod: systemtest med simulerat nätavbrott i testrigg, jämförelse mellan styrenhetens logg och tabellen GpsPoints
Hänvisning: K3, avsnitt 4 steg 4 och avsnitt 5 (GpsPoints)

### Krav 4: Functional suitability
Krav: När samma betalningsbegäran skickas upp till 5 gånger inom 60 sekunder debiteras kunden exakt en gång, med ett belopp som avviker 0,00 kr från P1 till P3.
Mått: antal debiteringar per resa och avvikelse i kronor från beräknat pris
Gränsvärde: 1 debitering per resa, 0,00 kr avvikelse
Mätmetod: integrationstest mot betaltjänstens testläge där begäran skickas om med samma resa-id
Hänvisning: K2, avsnitt 2 och avsnitt 4 steg 6

### Räkneuppgift: tillgänglighet
Tillåten nedtid är 100 − 99,7 = 0,3 procent av 30 dagar.
30 dagar = 720 timmar = 43 200 minuter.
43 200 × 0,003 = 129,6 minuter, alltså cirka 2 timmar och 10 minuter.

## 4. Skillnad mot ett annat par

Vi hade samma tre första egenskaper: Security, Safety och Reliability. Den största skillnaden var fjärdeplatsen, där den andra rangordningen valde Interaction capability (K4) eftersom 40 samtal per vecka är en stor belastning för en kundtjänst med sex anställda, medan jag behöll Functional suitability (K2) eftersom fel debitering skadar kunden ekonomiskt direkt och bryter mot prisreglerna P1 till P3. Skillnaden beror på att vi vägde belastningen på verksamheten olika mot skadan för den enskilda kunden.
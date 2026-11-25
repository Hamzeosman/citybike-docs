# GDPR-avvikelser i CityBike

## Personuppgiftsinventering

- Users: Id, Name, Personnummer, Email, Phone, PasswordHash, Status, CreatedAt. Name, Personnummer, Email och Phone är direkt identifierande, och personnummer är särskilt skyddsvärt enligt dataskyddslagen 3 kap. 10 §. Övriga kolumner hör till en identifierad person och är därför också personuppgifter.
- PaymentMethods: UserId, ProviderToken, CardLast4, ExpiryMonth, ExpiryYear. Raden är kopplad till en person via UserId. Fullständigt kortnummer lagras inte (det finns hos betaltjänsten), men token och de fyra sista siffrorna är ändå uppgifter om kundens betalkort.
- Bikes: Inga personuppgifter. Tabellen beskriver cyklarna (station, firmware, batteri, status) och innehåller ingen koppling till en kund.
- Stations: Inga personuppgifter. Tabellen beskriver fasta platser och deras kapacitet.
- Trips: UserId, StartStationId, EndStationId, StartedAt, EndedAt, PriceSek. UserId knyter resan till en person, och tillsammans visar kolumnerna var och när personen har rest och vad den har betalat.
- GpsPoints: TripId, Latitude, Longitude, RecordedAt. Via TripId och Trips.UserId kopplas varje position till en person. Positioner var 15:e sekund kan avslöja bostad, arbetsplats och vanor, vilket gör dem integritetskänsliga.

## A1
Rutin: R1
Vad: Personnummer krävs vid registrering trots att syftet kan nås på annat sätt; åldern kan kontrolleras med födelsedatum eller e-legitimation, och påminnelsefakturor behövs inte eftersom resan betalas med kort direkt.
Artikel: Art. 5.1 c, dataskyddslagen 3 kap. 10 §
Risk: Hög
Åtgärd: Ta bort kravet. Kontrollera ålder på annat sätt eller ta bara emot födelsedatum.
Testfall: Registrering utan personnummer ska fungera (systemtest).

## A2
Rutin: R2
Vad: Positioner och resor sparas utan tidsgräns, vilket ger cirka 44 miljoner positioner per säsong som kan avslöja kunders rörelsemönster långt efter att de behövdes.
Artikel: Art. 5.1 e, Art. 5.1 c
Risk: Hög
Åtgärd: Inför automatisk gallring: GpsPoints raderas 30 dagar efter avslutad resa, och i Trips ersätts UserId med ett anonymt värde när bokföringslagens krav på 7 år har löpt ut.
Testfall: Ett gallringsjobb körs mot en testdatabas med positioner som är 29 och 31 dagar gamla, och bara de som är 31 dagar gamla raderas (integration).

## A3
Rutin: R3
Vad: När kunden stänger kontot ändras bara Status till Inactive, så alla uppgifter finns kvar trots att kunden kan ha begärt att de ska raderas.
Artikel: Art. 17, Art. 5.1 e
Risk: Medel
Åtgärd: Vid kontoavslut raderas Users, PaymentMethods och GpsPoints för kunden, och UserId i Trips anonymiseras; endast det som bokföringslagen kräver sparas.
Testfall: En testkund avslutar kontot i appen och därefter finns inga rader med kundens namn, personnummer, e-post eller positioner kvar i databasen (system).

## A4
Rutin: R4
Vad: Kundtjänst delar ett gemensamt konto och lösenordet sprids i chatten, så det går inte att spåra vem som har gjort vad och lösenordet kan läcka.
Artikel: Art. 32, Art. 5.1 f, Art. 5.2
Risk: Hög
Åtgärd: Ge varje anställd ett personligt konto med tvåfaktorsinloggning och logga vem som läser och ändrar kunduppgifter.
Testfall: Två olika kundtjänstkonton loggar in och öppnar samma kund, och åtkomstloggen visar två rader med respektive användares id (integration).

## A5
Rutin: R4
Vad: Alla i kundtjänst ser alla kolumner i alla tabeller, inklusive personnummer, fast de inte behöver det för att hjälpa kunder.
Artikel: Art. 25, Art. 5.1 c, Art. 5.1 f
Risk: Hög
Åtgärd: Inför rollbaserad behörighet där kundtjänstrollen inte får se Personnummer och bara ser de kolumner som behövs för ärendet.
Testfall: Ett anrop till API:et med kundtjänstrollen returnerar kunduppgifter utan fältet Personnummer (integration).

## A6
Rutin: R5
Vad: Hela innehållet i varje anrop loggas i 12 månader, vilket betyder att personnummer, lösenord i klartext vid registrering och positioner hamnar i loggfiler som inte behövs för felsökning.
Artikel: Art. 5.1 c, Art. 5.1 e, Art. 32
Risk: Hög
Åtgärd: Logga inte anropens innehåll, eller maskera känsliga fält som Personnummer och Password, och spara loggarna högst 30 dagar.
Testfall: Ett registreringsanrop med personnummer och lösenord skickas till API:et i en testserver och loggfilen innehåller därefter inte någon av de två värdena (integration).

## A7
Rutin: R6
Vad: Alla kunder får nyhetsbrev med erbjudanden utan att ha fått möjlighet att tacka nej vid registreringen.
Artikel: Art. 6.1, Art. 21.2, marknadsföringslagen 19 §
Risk: Låg
Åtgärd: Lägg till en kryssruta för nyhetsbrev som inte är förkryssad vid registreringen och en avregistreringslänk i varje utskick.
Testfall: En kund som registrerar sig utan att kryssa i rutan finns inte med i nästa utskickslista (system).

## A8
Rutin: R7
Vad: Produktanalysverktyget behandlar kunders e-post och resor för CityBikes räkning utan något personuppgiftsbiträdesavtal.
Artikel: Art. 28
Risk: Medel
Åtgärd: Teckna ett personuppgiftsbiträdesavtal med leverantören innan mer data skickas, och pausa överföringen tills avtalet finns.
Testfall: Ansvarig för dataskydd granskar att ett undertecknat biträdesavtal finns innan integrationen aktiveras i produktion, och godkännandet dokumenteras (acceptans).

## A9
Rutin: R7
Vad: Personuppgifter överförs till en leverantör som lagrar dem i USA utan att det är klarlagt vilken grund för överföring som gäller, och e-postadressen behövs inte för användningsstatistik.
Artikel: Kapitel V (Art. 44, 45 och 46), Art. 5.1 c
Risk: Medel
Åtgärd: Kontrollera om leverantören är certifierad enligt EU–US Data Privacy Framework eller teckna standardavtalsklausuler, och skicka bara ett pseudonymiserat id i stället för e-post och kund-Id.
Testfall: Ett anrop till analysverktyget fångas upp med en testdubbel och innehållet kontrolleras så att varken e-postadress eller Users.Id finns med (integration).

## A10
Rutin: R8
Vad: Appen saknar information om hur personuppgifter behandlas, så kunderna får inte veta ändamål, rättslig grund, lagringstid eller sina rättigheter.
Artikel: Art. 12, Art. 13
Risk: Medel
Åtgärd: Skriv en integritetspolicy och visa länken på registreringssidan innan kontot skapas.
Testfall: Registreringssidan visar en länk till integritetspolicyn innan kunden kan skicka formuläret, och länken öppnar en sida med ändamål och lagringstider (system).

## A11
Rutin: R8
Vad: Det finns varken förteckning över behandlingar eller konsekvensbedömning, trots att behandlingen är löpande och omfattar positionsdata i stor skala.
Artikel: Art. 30, Art. 35, Art. 5.2
Risk: Medel
Åtgärd: Upprätta en förteckning över behandlingar och gör en konsekvensbedömning för positionsdatan i GpsPoints.
Testfall: Ledningen och dataskyddsansvarig går igenom förteckningen och konsekvensbedömningen och godkänner dem skriftligt innan nästa säsong (acceptans).

## A12
Rutin: R11
Vad: Lösenord lagras som SHA-256 utan salt, vilket är en snabb hash där lika lösenord får samma värde och kan knäckas med förberäknade tabeller om databasen läcker.
Artikel: Art. 32, Art. 25
Risk: Hög
Åtgärd: Byt till en långsam lösenordshash med salt, till exempel PBKDF2 via ASP.NET Core Identity eller Argon2id, och hasha om befintliga lösenord vid nästa inloggning.
Testfall: Två användare med samma lösenord får olika värden i PasswordHash och båda kan logga in (enhet).

## Rutiner i ordning

Rutin: R9
Bedömning: i ordning. Säkerhetskopior behövs för att kunna återställa data efter ett fel (Art. 32.1 c), och 90 dagar är en begränsad tid. Det förutsätter att raderingar enligt A3 körs igen om en kopia återställs, så att raderade kunder inte kommer tillbaka.

Rutin: R10
Bedömning: behandlas separat i blocket Incident R10.

## Incident R10
Tidpunkt för kännedom: tisdag 3 mars 2026 14:20
Frist för anmälan (datum och klockslag): fredag 6 mars 2026 14:20
Anmäla till IMY: Ja
Informera berörda kunder: Nej
Motivering: Namn, e-postadress och telefonnummer för 2 100 kunder har hamnat hos ett externt företag som inte har rätt till dem, och CityBike kan inte själv kontrollera att filen raderas. Uppgifterna är inte känsliga, men de räcker för riktat bedrägeri och nätfiske mot många personer, så det går inte att säga att risken är osannolik och incidenten ska anmälas enligt Art. 33. Risken bedöms inte som hög, eftersom filen inte innehöll personnummer, kortuppgifter eller positioner och mottagaren är ett företag och inte en angripare, så kunderna behöver inte informeras enligt Art. 34. Bedömningen ändras till Ja om mottagaren inte bekräftar att filen har raderats. Incidenten ska också dokumenteras internt enligt Art. 33.5.
Åtgärder för att förhindra upprepning:
1. Servicebrev skickas via e-posttjänsten (S6) direkt från systemet, så att ingen behöver exportera kundlistor som CSV.
2. Rätten att exportera kunduppgifter begränsas till de roller som behöver den, och tekniker får ingen sådan behörighet.
3. Exporter som ändå behövs innehåller bara de kolumner som krävs och skickas krypterade, med lösenordet via en annan kanal.
4. Personalen utbildas i incidenthantering så att incidenter rapporteras direkt och fristen på 72 timmar kan hållas.

## Kontrollfrågor

1. Enligt dataskyddslagen 3 kap. 10 § får personnummer behandlas utan samtycke när det är klart motiverat med hänsyn till ändamålet, vikten av en säker identifiering eller något annat beaktansvärt skäl, till exempel när en förväxling kan få allvarliga följder vid kreditgivning. Skälet gäller inte CityBikes registrering, eftersom åldern kan kontrolleras med födelsedatum eller e-legitimation och kunden betalar med kort direkt efter resan, så det finns inga fakturor som kräver säker identifiering.
2. Med Status Inactive finns namn, personnummer, kontaktuppgifter, resor och positioner kvar i databasen, i loggar och hos analysverktyget. Kunden har rätt till radering enligt Art. 17, och uppgifterna får inte sparas längre än nödvändigt enligt Art. 5.1 e. Det enda som får sparas är det som en annan lag kräver, till exempel bokföringsunderlag.
3. Det är ett integrationstest. Behörighetsregeln ligger i API:et och testet kontrollerar att autentisering, rollen och datan från databasen samverkar i ett riktigt anrop, så fråga tre i testnivåkartan avgör. En enhet kan inte visa att fältet faktiskt saknas i det svar som adminpanelen får.
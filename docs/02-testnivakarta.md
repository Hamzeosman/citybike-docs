# Testnivåkarta CityBike

## T1
Nivå: enhet
Motivering: PriceCalculator testas som ren beräkningslogik utan databas, nätverk eller andra klasser, så ingen av de tre första frågorna gäller och fråga fyra avgör.

## T2
Nivå: enhet
Motivering: Taket i P3 kontrolleras direkt i PriceCalculator utan några beroenden, så det är ett enhetstest enligt fråga fyra.

## T3
Nivå: integration
Motivering: API:et körs i en testserver mot en riktig SQL Server-databas så att flera delar samverkar, men inte hela kedjan i en driftlik miljö, så fråga tre avgör.

## T4
Nivå: enhet
Motivering: Upplåsningsklienten är ersatt av en testdubbel, så BookingService testas isolerat utan riktiga beroenden och fråga fyra gäller.

## T5
Nivå: system
Motivering: Hela kedjan körs genom kundappen (S1), API:et (S3) och en simulerad styrenhet, alltså flera systemdelar tillsammans, så fråga två avgör.

## T6
Nivå: acceptans
Motivering: Pilotkunderna använder appen och projektledaren som beställare avgör om resultatet godkänns, så fråga ett gäller.

## T7
Nivå: integration
Motivering: Repositoryt testas mot en riktig SQL Server-databas så att koden och databasen samverkar, vilket gör att fråga tre avgör.

## T8
Nivå: system
Motivering: Lasttestet körs mot en driftlik testmiljö där hela systemet är igång, så fråga två avgör, och det är ett icke-funktionellt test av svarstid.

## T9
Nivå: enhet
Motivering: IsAdult testas som ren logik där dagens datum skickas in som parameter, så testet blir oberoende av systemklockan och fråga fyra gäller.

## T10
Nivå: acceptans
Motivering: Ekonomiansvarig som verksamhetsföreträdare avgör om kvittot stämmer med P1 till P3, så fråga ett gäller.

## T11
Nivå: integration
Motivering: Anropet går genom den riktiga HTTP-stacken med routing och autentisering i en testserver i samma process, men utan övriga delar, så fråga tre avgör.

## T12
Nivå: system
Motivering: Hela resflödet från registrering till betalning körs genom alla systemdelar i testmiljön med betaltjänstens testläge, så fråga två avgör.

## T13
Nivå: enhet
Motivering: EmailValidator testas med en enda inmatning utan beroenden, så fråga fyra gäller.

## T14
Nivå: acceptans
Motivering: Kundtjänst som användare av adminpanelen avgör genom att skriva under protokollet, så fråga ett gäller.

## T15
Nivå: integration
Motivering: StationService och den riktiga databasen samverkar för att räkna lediga cyklar, så fråga tre avgör.

## T16
Nivå: system
Motivering: Firmware, styrenheter i en testrigg och API:et samverkar i en driftlik uppställning där hela kedjan med upplåsning och positionsrapportering kontrolleras, så fråga två avgör.

## Sammanställning
Enhet: 5
Integration: 4
System: 4
Acceptans: 3

Fördelningen är flackare än pyramiden på bild 6, eftersom ett riktigt projekt skulle ha många fler enhetstester i botten än system- och acceptanstester i toppen, medan de här testfallen är valda för att visa alla nivåer.

## Eget testfall
Krav: Krav 1: Security i docs/01-kvalitetsanalys.md
Givet: två testkonton A och B, där konto B har 50 resor i tabellen Trips och konto A är inloggat
När: konto A anropar GET /trips/{id} för var och en av konto B:s 50 resor
Då: 100 procent av de 50 anropen ger svaret 403 eller 404, och 0 resor från konto B returneras
Nivå: integration
Testtyp: icke-funktionellt (säkerhet), svartlåda

## Kontrollfrågor
1. Felet hittas billigast på enhetsnivå, eftersom det ligger i PriceCalculator där påbörjade minuter avrundas nedåt i stället för uppåt. T1 ligger närmast att fånga det, men den testar bara hela minuter (18 minuter), så det behövs ett gränsvärdestest med till exempel 61 sekunder för att felet ska upptäckas.
2. T16 var svårast att placera. Jag tvekade mellan integration och system, eftersom testriggen inte är den riktiga driften men ändå kör firmware, styrenheter och API tillsammans genom hela kedjan.
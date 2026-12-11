# Teknisk motivering: Integration

## Beslut
Integration ska få stoppa en merge även när Kvalitet och Bygg är gröna, eftersom API:t måste fungera tillsammans med databaserna.

## Vad den stoppar och vad den släpper igenom
I CI-körning #173 testade vi att en användare utan inloggning inte kunde ta bort en tur. Testet förväntade sig statuskod 401 men fick 200. Integration blev röd och Image-jobbet hoppades över.

Röd körning: [Integration – CI #173](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/actions/runs/43656469302/job/132635967997)

Kontrollen upptäcker däremot inte alla problem, exempelvis om en knapp visas fel i användargränssnittet.

## Alternativet vi valde bort
Ett möjligt alternativ är att använda mockade databaser. Det skulle ge snabbare tester men kan missa fel i SQL-frågor och databasanslutningar. Därför föredrar jag tester mot riktiga databaser.

## Priset
Kontrollen tar extra tid eftersom PostgreSQL och MongoDB måste startas och fyllas med testdata. Körningen ovan tog 1 minut och 13 sekunder. Vi behöver också underhålla testerna och undersöka fel som kan bero på testmiljön.

## Vad som hade fått mig att byta
Om testerna ofta misslyckades på grund av testmiljön skulle jag överväga att använda mockar för enklare tester, men behålla riktiga databaser för viktiga API-tester.

## Dokumentationen jag läste
Sidan: [GitHub Docs – PostgreSQL service containers](https://docs.github.com/en/actions/tutorials/use-containerized-services/create-postgresql-service-containers)

Läst: 2026-12-11

Det som avgjorde: Dokumentationen förklarar hur PostgreSQL startas som en service och hur `pg_isready` kontrollerar att databasen är redo innan testerna körs. Det används i vår `ci.yml`.

Det den inte svarade på: Vilka API-funktioner vi behöver testa i Utpost.

## Underskrift
Osman Jemal, 2026-12-11

Jag har skrivit det här själv och kan försvara det muntligt.

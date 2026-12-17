# Kunskapslogg – Osman Jemal Said

Cloud, CI/CD och arbetsmetodik + Avancerad fullstackutveckling

## Sammanfattningstabell

| Kursmål | Post i vecka | Var det syns i mitt arbete | VG |
|---|---|---|---|
| Cloud 1 – Hosting | 44 | [PR #223](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/223) | |
| Cloud 2 – Serverless | 45 | [PR #134](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/134), [PR #133](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/133) | |
| Cloud 3 – CI | 39 | [PR #12](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/12) | |
| Cloud 4 – Docker | 41 | [PR #66](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/66) | |
| Cloud 5 – Kvalitetssäkring | 40 | [PR #36](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/36), [PR #100](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/100) | |
| Cloud 6 – Arbetsmetodik | 40 | [PR #35](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/35), [PR #36](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/36) | |
| Fullstack 1 – NoSQL | 41 | [PR #100](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/100) | |
| Fullstack 2 – GraphQL | 42 | [PR #100](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/100) | |
| Fullstack 3 – TypeScript | 40 | [PR #35](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/35), [PR #206](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/206) | |
| Fullstack 4 – Ramverk | 38 | [PR #135](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/135), [PR #206](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/206) | |
| Fullstack 5 – Routing och state | 39 | [PR #135](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/135) | |
| Fullstack 6 – Rendering och prestanda | 48 | [PR #133](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/133), [Labb v48](https://github.com/Osman20108/utpost-perf-osman/pull/1) | |
| Fullstack 7 – Struktur | 48 | [PR #223](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/223), [PR #206](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/206) | |
| Fullstack 8 – OWASP | 46 | [PR #153](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/153) | |
| Fullstack 9 – Headless CMS | 47 | [PR #223](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/223) | |

---

## Vecka 38 – Ramverket och arbetssättet

**Kursmål:** Fullstack 4

### Vad jag förstått

Vue är ett ramverk som hjälper mig att bygga frontend. Jag kan dela upp en sida i mindre komponenter. Det gör att koden blir lättare att läsa, testa och ändra. När data ändras kan Vue uppdatera det som visas på sidan.

### Var det syns i mitt arbete

- [PR #135 – Bilduppladdning](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/135)
- [PR #206 – Höjdprofil](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/206)

Jag har arbetat med bilduppladdning och anpassat en komponent för höjdprofilen i Vue.

### Kvar att förstå

Hur jag bäst delar upp stora komponenter.

---

## Vecka 39 – Routing, state och CI

**Kursmål:** Fullstack 5 · Cloud 3

### Vad jag förstått

**Fullstack 5:**

Routing gör att användaren kan gå mellan olika sidor utan att hela webbplatsen behöver laddas om. Vue Router hjälper mig att hantera olika sidor och läsa information från adressen. State är data som appen behöver komma ihåg, till exempel information om en användare eller en tur.

**Cloud 3:**

CI betyder Continuous Integration. CI kontrollerar koden automatiskt när någon gör en ändring. GitHub Actions kan köra tester, lint och build. Det hjälper gruppen att hitta fel innan koden mergas till main.

### Var det syns i mitt arbete

**Fullstack 5:**

- [PR #135 – Bilduppladdning](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/135)

Jag har använt `useRoute()` för att läsa information från aktuell route när jag arbetade med bilduppladdning.

**Cloud 3:**

- [PR #12 – CI-pipeline](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/12)

Jag har arbetat med GitHub Actions och lagt till kontroller för kvalitet och build.

### Kvar att förstå

Hur state delas mellan flera komponenter och hur CI kan bli snabbare.

---

## Vecka 40 – TypeScript och kvalitetssäkring

**Kursmål:** Fullstack 3 · Cloud 5, 6

### Vad jag förstått

**Fullstack 3:**

TypeScript hjälper mig att hitta vissa fel innan programmet körs. Jag kan bestämma vilken typ av data en funktion eller komponent ska ta emot. Det gör koden lättare att förstå och minskar risken för fel.

**Cloud 5:**

Kvalitetssäkring handlar om att kontrollera att koden fungerar bra. Enhetstester testar mindre delar av koden. Integrationstester testar flera delar tillsammans. Lint, typecheck och build hjälper också till att hitta fel.

**Cloud 6:**

Jag har förstått varför det är viktigt att arbeta med issues, branches och pull requests. När jag arbetar på en egen branch kan andra i gruppen granska mina ändringar. Dokumentation gör det också lättare för gruppen att förstå projektet.

### Var det syns i mitt arbete

**Fullstack 3:**

- [PR #35 – README](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/35)
- [PR #206 – Höjdprofil](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/206)

Jag har dokumenterat projektets TypeScript-struktur och typecheck. Jag har också arbetat med höjdprofilen i klienten.

**Cloud 5:**

- [PR #36 – Teststrategi](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/36)
- [PR #100 – Integrationstester](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/100)

Jag har skrivit en teststrategi och arbetat med integrationstester i Vitest.

**Cloud 6:**

- [PR #35 – README](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/35)
- [PR #36 – Teststrategi](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/36)

Jag har arbetat med egna branches och pull requests. Jag har fått feedback från gruppen och gjort ändringar efter granskningen.

### Kvar att förstå

Mer avancerade typer i TypeScript och bättre testmetoder.

---

## Vecka 41 – NoSQL och containrar

**Kursmål:** Fullstack 1 · Cloud 4

### Vad jag förstått

**Fullstack 1:**

MongoDB är en NoSQL-databas där data sparas som dokument. PostgreSQL sparar data i tabeller. MongoDB kan vara bra när data behöver ha en flexibel struktur. I projektet används MongoDB bland annat för turloggar.

**Cloud 4:**

Docker hjälper mig att köra olika delar av projektet i containrar. Med Docker Compose kan flera containrar startas tillsammans. Det gör att gruppen kan använda samma miljö. Healthchecks kontrollerar att tjänsterna är redo.

### Var det syns i mitt arbete

**Fullstack 1:**

- [PR #100 – Integrationstester](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/100)
- [Min commit med MongoDB-test](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/commit/4df6e23695deab12eb0a3593ab484f7fafe99596)

Jag har skrivit ett test som skapar ett dokument i MongoDB, läser dokumentet och sedan tar bort det. Testet kontrollerar att dokumentet innehåller rätt data.

**Cloud 4:**

- [PR #66 – Docker](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/66)

Jag har arbetat med Dockerfiles för API och klient. Jag har också testat att projektet fungerar med Docker Compose.

### Kvar att förstå

Index i MongoDB och Docker i större system.

---

## Vecka 42 – GraphQL

**Kursmål:** Fullstack 2

### Vad jag förstått

GraphQL gör att klienten kan fråga efter den data som behövs. Med en query hämtar jag data och med en mutation kan jag ändra data. Jag har också lärt mig om N+1-problemet. DataLoader kan samla flera databasfrågor och minska antalet frågor till databasen.

### Var det syns i mitt arbete

- [PR #100 – GraphQL och integrationstester](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/100)
- [Min commit med GraphQL-tester](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/commit/4df6e23695deab12eb0a3593ab484f7fafe99596)

Jag har skrivit tester som hämtar guider och turer genom GraphQL. Jag har också testat att en användare utan inloggning inte kan skapa en tur.

Jag har skrivit ett test som kontrollerar att antalet databasfrågor med DataLoader är högst fyra för en viss GraphQL-fråga.

### Kvar att förstå

GraphQL och DataLoader i större system.

---

## Vecka 44 – Hosting och moln

**Kursmål:** Cloud 1

### Vad jag förstått

Hosting betyder att en app körs på en server så att andra kan använda den via internet. En app kan köras lokalt eller i molnet. I projektet används Azure Container Apps. Molnet kan hjälpa till med drift och skalning, men lagring och kostnader är också viktiga.

### Var det syns i mitt arbete

- [PR #223 – Arkitekturdiagram](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/223)
- [PR #133 – Bildhantering och staging](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/133)

Jag har gjort ett arkitekturdiagram som visar hur klienten, API:et och databaserna körs i Azure. Jag har också dokumenterat skillnaden mellan den lokala miljön och staging.

Lokalt används permanenta databasvolymer. I staging används inte permanenta databasvolymer. Det betyder att data kan försvinna när containrarna ersätts.

### Kvar att förstå

Kostnader, backup och permanent lagring i molnet.

---

## Vecka 45 – Serverless

**Kursmål:** Cloud 2

### Vad jag förstått

Serverless betyder att jag kan köra kod utan att själv behöva hantera hela servern. En funktion kan startas när den får en förfrågan. I projektet används Azure Functions för bildhantering. En cold start kan göra den första förfrågan långsammare.

### Var det syns i mitt arbete

- [PR #134 – Azure Functions](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/134)
- [PR #133 – Bildhantering](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/133)

Jag har lagt till och testat en Azure Function lokalt. Jag har också arbetat med att flytta bildhanteringen från API:et till funktionen.

Jag har skrivit tester som kontrollerar vad som händer när funktionen fungerar och när den skickar tillbaka ett fel.

### Kvar att förstå

Cold starts, skalning och kostnader för serverless.

---

## Vecka 46 – OWASP

**Kursmål:** Fullstack 8

### Vad jag förstått

OWASP hjälper utvecklare att förstå vanliga säkerhetsproblem i webbapplikationer. Det är viktigt att kontrollera data som kommer från användaren. Kontroller i frontend räcker inte eftersom någon kan skicka en förfrågan direkt till API:et. Backend måste också kontrollera data och användarens behörighet.

### Var det syns i mitt arbete

- [PR #153 – Validering och säker felhantering](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/153)
- [PR #100 – Integrationstester](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/100)

Jag har arbetat med validering i backend med Zod och säker felhantering. Felaktig data ska kunna ge status 400 utan att interna detaljer visas för användaren.

Jag har också skrivit ett test som kontrollerar att en användare utan inloggning inte kan skapa en tur genom GraphQL.

### Kvar att förstå

Hur jag kan upptäcka fler säkerhetsproblem innan publicering.

---

## Vecka 47 – Headless CMS

**Kursmål:** Fullstack 9

### Vad jag förstått

Ett Headless CMS används för att hantera innehåll. Innehållet och frontend är separerade. I projektet används Contentful. API:et kan hämta innehåll från Contentful. En webhook kan meddela systemet när innehållet ändras.

### Var det syns i mitt arbete

- [PR #223 – Arkitekturdiagram](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/223)

Jag har dokumenterat Contentful i mitt arkitekturdiagram. Diagrammet visar hur CMS är kopplat till projektet och hur API:et hämtar innehåll.

Mitt arbete har varit att förstå och dokumentera CMS-integrationen.

### Kvar att förstå

Hur jag själv bygger en CMS-integration med webhooks.

---

## Vecka 48 – Rendering, prestanda och struktur

**Kursmål:** Fullstack 6, 7

### Vad jag förstått

**Fullstack 6:**

Rendering handlar om hur innehållet visas i webbläsaren. Stora bilder och mycket JavaScript kan göra en sida långsam. Lighthouse kan användas för att mäta prestanda. LCP mäter när det största synliga innehållselementet visas och CLS mäter oväntade förändringar i sidans layout.

**Fullstack 7:**

En bra struktur gör det lättare att förstå och ändra ett projekt. Klient, API, databas och andra tjänster har olika uppgifter. När koden delas upp på ett bra sätt blir det också lättare att testa och hitta fel.

### Var det syns i mitt arbete

**Fullstack 6:**

- [PR #133 – Prestandamätning](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/133)
- [Labb v48 – Prestandabudget](https://github.com/Osman20108/utpost-perf-osman/pull/1)

Jag har mätt API:ets prestanda före och efter att bildhanteringen flyttades till en Azure Function.

I labben har jag använt Lighthouse för att mäta webbplatsens prestanda. Jag har lagt till en prestandabudget i CI och kontrollerat att jobbet blir rött när gränserna överskrids.

**Fullstack 7:**

- [PR #223 – Arkitekturdiagram](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/223)
- [PR #206 – Höjdprofil](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/206)

Jag har gjort ett diagram som visar hur projektets olika delar hänger ihop. Jag har också arbetat med en separat Vue-komponent för höjdprofilen och kopplat den till befintlig data.

### Kvar att förstå

Hur jag kan förbättra prestandan och strukturen i större projekt.

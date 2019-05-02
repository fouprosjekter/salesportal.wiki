# Salesportal

# Oversikt

Dette er et FoU prosjekt for å se på hvordan man kan lage en en salgsportal (ala finn.no eller craigslist.org) som en single page app, altså bare en enkelt side uten noe sidenavigering.

Under er bilde henta fra prototype, for å gi et inntrykk av hva dreier seg om. Data er hentet fra leilighetsportal i Georgia, brukte dette da søkte etter leiligheter mens bodde i hovedstaden Tbilisi en periode. Kjører i lokal testmodus her, annonsedata indeksert direkte i Lucene men kan også indekseres i Elasticsearch.

Som de fleste slike portaler så oppdaterer filtervalgene og tellerne seg dynamisk etter som en velger det ene eller andre. "This only" er et hurtigvalg for å velge kun en av kategoriene, f.eks om ute kun etter leiligheter i ett bestemt område (eller få områder, bare trykke "This only" på ene av de og så legge til). Usikker på nytteverdi kontra tillegg i kompleksitet i brukergrensesnitt. Litt som "Select all/select none" men hurtigere tilgang for tilfellet bare er interessert i en enkelt verdi, og konsistent gjennom hele facet-treet fra type annonse og ned.

Fullstørrelse bilde [her](https://raw.githubusercontent.com/salesportal/salesportal/master/screenshots/screenshot_faceted_search.png).

![salgsportal prototyp](https://raw.githubusercontent.com/salesportal/salesportal/master/screenshots/screenshot_faceted_search.png)

## FoU Mål
 - lage en salgsportal med faceted search (valg ut fra kategorier slik som Bolig -> Enebolig / Rekkehus / Leilighet / ...)
 - presse grensene litt for hva en kan gjøre med Ajax-teknologi.
 - oppdatere meg på Elasticsearch
 - oppdatere meg på S3 og andre sky-lagringstjenester
 - lage et enkelt rammeverk for å annotere entitets-klasser (med Java annotasjoner) for faceted search, disse skannes med Java reflection for å finne mulig søkefiltre og kategoriseringer.
 
 ## Kanskje-mål
 - brukergrensesnitt for innlogging og legge inn og oppdatere annonser, bra mulighet til å teste nye webteknologier for vanlige input forms sider.
 
 ## Ikke-mål
  - starte en egen salgsportal
  - sende meldinger mellom brukere
  - epost utsending
  - billing
 
## Mulige nyvinninger
 
Største nyvinningen her (om fungerer) er at hele salgsportalen er en single page application. Når man besøker siden så vises alle annonsene som finnes i hele salgsportalen, inntil man begynner å filtrere på vanlig vis. Så om det er en million annonser for alt fra biler til hus til hva som helst, så vises alle sammen på førstesiden (dette er "presse grensene for Ajax-teknologi" biten)

Høres ikke veldig nyttig ut at man viser 1 million annonser samtidig (hvem vil scrolle gjennom en million annonser for å finne det de er på jakt etter?) men fordelen er at man kommer rett inn på sida der en raskt kan filtrere ut det man ønsker. Å vise alle er da mere gimmick men gjør også at en får et helt konsistent single page grensesnitt.

En annen nyvinning kan være å anvende kun blob storage (S3 for AWS eller Azure Blob Storage for Azure) for lagring. Dette er den rimeligste varianten av lagring. Koden jeg har i dag er ment å bruke Amazon DynamoDB for låsing mens man oppdaterer en annonse men dette bør være unødvendig, jeg beskriver nedenfor det design hvor slik låsing antakelig kan unngås.

## Ulemper ved single page grensesnitt

For at grensesnittet skal gi mening så må man nesten la filtreringsviewet og annonsegalleriet scrolle uavhengig, dvs de har egne scrollbars. Dette er forskjellig fra finn.no eller elkjop.no hvor filtreringsviewet scroller sammen med galleriviewet. Sistnevnte er slik sett enklere for en del brukere som ikke er vant med at det er multiple scroll-muligheter på en webside. Desktopapplikasjoner har så klart allerede multiple scrollere men det er ikke alle web-brukere som anvender såpass avanserte desktopapplikasjoner, og i en webkontekst forventer man uansett at den skal være mer som en webside og ikke en desktopapplikasjon.

Ellers er det ikke mye ledig plass for betalte plasseringer eller reklame der, om en skulle drive dette som en faktisk salgsportal (som er ikke-mål).

# Status

Har en fullstack implementasjon av hovedsiden inklusive Javascript annonsegalleri og facet selection (filtrering) implementasjon som støtter dette, trengs noe mer unit tester og annen testing og den vanlige mengden bugfikser.
Har ikke noe implementasjon av visning av selve annonsenevisningen, dette er likevel ganske rett fram HTML så kanskje ikke så utfordrende.

Ikke testet med et veldig stort antall annonser ennå, er det som blir utfordringen. Testet i nettleser med stort antall rektangler for å se at nettlesere faktisk takler dette.

# Design

## Standarder/teknologier
 - vanlig J2EE web fil som kan deployes på en applikasjonsserver.
 - JPA for relasjonsdatabase tilgang

## Biblioteker
- Jetty - kjører denne som web container for enkel testing.
- klientbibliotek for Elasticsearch.
- klientbibliotek for AWS.
- EclipseLink (JPA)

## Eksterne systemer
 - kjører mot AWS S3 men burde kunne enkelt portes til å benytte f.eks Azure Blob Storage.
 - kjører mot Elasticsearch for faceted/fritekst søk og filtrering.
 
## Klientside mot serverside integrasjon

### Utfordringer

Den vanskeligste delen å løse her er hvordan vise så mange bilder uten å laste ned alle sammen på samme tid. For å løse dette legger man inn en Javascript listener på at brukeren scroller galleriet som viser annonsene.

I alle søkeresultater vil man motta antall annonser, om en også har en fast bredde/høyde for visning av hver annonse (f.eks 320x320) så kan man da finne ut hvor stor plass det tar i nettleservinduet kun ut fra antall søkeresultater.


### Faceted search

Faceted search skjer ved posting av JSON av alle valgte kriterier og eventuelt fritekst søk. Tilbake får en totalt antall treff, og også antallet treff i hver av søkekategorien, vises i parantes etter kategori slik som _Leiligheter (123)_.

Selve facetviewet er implementert i plain Javascript uten eksterne avhengigheter, er modellert noenlunde MVC der dynamisk HTML element instansiering [er skilt ut](https://github.com/salesportal/salesportal/blob/master/webpages/src/main/webapp/js/facetviewelements.js) slik at en relativt enkelt kan endre utseende, styling er også skilt ut i CSS.


### Annonsealleri

Dette er den vanskeligste komponenten siden den må kunne vise mange elementer.

Løsningen er ganske enkel:
Galleriet består av en div-tag som er satt til beregnet høyde (antall rader ganger annonsehøyde, samt noe spacing). Dette gjør at scrolleren justerer høyde riktig, selv om ikker er noen elementer i viewet.
I denne diven har en øverst en annen div-tag. Høyden på sistnevnte justeres etterhvert som brukeren scroller nedover slik at en i den faktiske HTMLen kun har denne div-tagen og rader med de annonsebildene som vises for det som er på skjermen akkurat i øyeblikket.
Etterhvert som brukeren scroller vil en da kalle mot serveren med Ajax for å hente ned informasjon for de annonsene som vises samt muligens preload av annonser som er rett etter disse (slik at videre scrolling allerede har bilder nedlastet).
Alle resultat bildene som skal vises på en gang sendes som en enkelt konkatenert HTTP respons content. Dette i motsetning til å sende en enkelt Ajax HTTP request for hver av annonse-bildene.

Så selv om galleriet ser ut for brukeren til å ha veldig mange elementer så er det bare en stor div samt bildene som vises på skjermen der og da som befinner seg i HTMLen. Om brukeren scroller raskt så vises bare rektangler inntil bildene er lastet ned, noe som er raskt når bare behøver laste ned det som vises til enhver tid.

Javascript galleriet har mulighet til å cache nedlastede bilder, slik at når brukeren begynner å filtrere og kanskje bare har noen hundre resultater, så vil alle disse caches i nettleseren for at bildene dukker opp uten noen nedlasting.

## Serverside

### VM
På serveren kjører VMer, evt. med loadbalancing foran, helst med loadbalancer som sender requests fra samme maskin til samme server for en gitt session (mere cache vennlig).

### S3

På serversiden så bør man kunne man anvende en enkel lagringsmetodikk

 - annonsedata som XML, små (5-10K) og mellomstore (50-100K) skalerte bilder konkateneres og lagres som en enkelt blob (fil) i S3.
 - bilde-originalene (de som vises om går inn på en enkelt annonse) er lagret med en fil hver.
 
 Å konkatenere filene over har har en del fordeler
  - atomisitet i lagring, annonsen er i synk (bortsett fra de store bildene, men en kan falle tilbake på de mellomstore skalerte om de store ikke har blitt lagret i S3 ennå og en bruker går inn og ser på annonsen mens er lastet opp)
  - S3 gjør billing for 100KB uansett om fila er mindre, så det lønner seg å lagre filer som er større enn 100K. Miniatyrbildet på 5K ville gitt 95% kostnadstap med dette. Det spørs likevel om besparelsen utgjør noe nevneverdig i forhold til størrelsen på de store bildene (500K til 1MB per stykk).
  
Det har også ulempen at det er kostbart å hente ut miniatyrbildet for annonsen. Dette kan en løse ved å cache lokalt hos VMen. Miniatyrbilder tar så lite plass at en kan cache de i EBS (Elastic Block Store - den "lokale harddisken" som er satt opp mot VMen i skyen). 1 million miniatyrbilder for samme antall annonser burde ikke ta mere enn 5-10 GB med lagringsplass med en fil per bilde, slik at det er direkteaksess til hvert bilde.

Siden en viser alle annonser på førstesiden, vil det ikke ta lang tid etter opplasting før man har dette i cachen. Man kunne også skrive til cachen i det brukeren legger inn eller oppdaterer en annonse men dette vil ikke fungere om en har load balancing, kun om det er en enkelt VM siden EBS tilhører en enkelt VM.

En kunne eventuelt se på memcached eller redis eller lignende løsninger for caching slik at slipper problematikken med session lokalitet.


### Elasticsearch

Elasticsearch integrasjon er ganske standard, denne er bygd for å gjøre faceted search og mye annet rart, kombinert med fritekstsøk.


### Flyt for søk, sett fra VM

Ved invokasjon av søk mot serveren vil da VMen
 1. se i en lokal cache for søkekriterier (i minne) for å slippe å kalle mot Elasticsearch hver gang for å få 1 million søkeresultater.
 2. evt. om ikke søkekriterie er i cachen, kalle mot Elasticsearch for å finne hvilke annonser som treffer. Dette gir tilbake tittel på annonsen og en GUID som kan benyttes til å finne annonsa på disk. Begge er lagret i Elasticsearch.
 3. VM lagrer søkeresultat i minnecache, sender søkeresultat tilbake til nettleseren, kun antall resultater.
 5. nettleser-galleriet i nettleseren vil spørre med REST etter en liste over miniatyrbilder for det som vises på skjermen akkurat nå. Dette gjør den ved å sende indeks for annonser som skal vises (annonse 10000 til 10030) samt søkekriteriene som ga dette.
 6. VM finner søkeresultat i minne-cache, finne GUIDer for indeksene, se om miniatyrbilder er på EBS-volumet, om noen ikke er der så hente de konkatenerte annonsedataene fra S3, hente ut miniatyrbilde og lagre de i lokal cache på EBS.
 7. VM konkatenerer alle miniatyrbildene og returnerer de i HTTP respons til Javascript galleriet.
 
I dagens implementasjon sender VMen tilbake alle GUIDene som er søketreff men dette er ikke skalerbart til 1 million annonser, til og med om gzip-komprimert. Ingen ønsker å gå til en nettside og så gjøre en nedlasting på flere MB for å vise førstesida.

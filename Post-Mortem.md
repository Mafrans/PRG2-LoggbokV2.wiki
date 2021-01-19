# Post mortem

### Inledning

Arbetets syfte är att utveckla en applikation där en användare kan skriva inlägg till en digital loggbok — detta görs genom en kombination av MVC-design, ett användargränssnitt och ett databassystem. Inspirationen till projektet kom ifrån en kombination av bloggar och chattprogram, jag ville göra ett mer strömlinjeformat bloggsystem.

### Bakgrund
Innan arbetet började gjordes en simpel skiss och sedan ett mer avancerat klassdiagram, jag valde även vilka teknologier jag ville använda.

**Språk:** Projektet är skrivet i Kotlin, men det finns inkluderade Java-klasser som definierar databas-kopplingar. Kotlin är ett språk som har support för Java-klasser och Java-bibliotek, så det är mycket praktiskt för att skriva Java-applikationer utan att behöva kämpa med Java i någon större utsträckning.

**Gränssnitt:** Gränssnittet är en [NanoHTTPD](https://github.com/NanoHttpd/nanohttpd)-webbserver och [FreeMarker](https://freemarker.apache.org/) för intern template-logik. Själva webbsidan är skriven i HTML med [Bootstrap 5](https://getbootstrap.com/). Jag ville göra ett gränssnitt i HTML då det blir allt vanligare i riktiga applikationer och är ett mycket praktiskt verktyg för att visa och redigera data på ett användarvänligt sett. Bootstrap används för att stila webbsidan och ser till att den är användarvänlig.

**Databas:** Projektet använder en [MongoDB](https://www.mongodb.com/)-databas, och använder ORM-systemet [Morphia](https://morphia.dev/landing/index.html) för att skapa kopplingar mellan databasen och Java-klasser. Genom ORM-systemet kan stora delar av databas-koden förenklas och standardiseras.

![Klassdiagram och Skiss](https://i.imgur.com/HV8hq56.png)

### Positiva erfarenheter

Kombinationen av Morphia och MongoDB var en otroligt praktisk genväg för att ta sig runt större delen av databas-hanteringen utan att tappa någon funktionalitet, det funkade väldigt effektivt och det gick fort att sätta ihop ett fungerande system. På grund av att mycket av koden avlastades på bibliotek som NanoHTTPD, Morphia och FreeMarker blev själva projektet väldigt simpelt och dokumentationen straight-forward, vilket gör att dokumentationen kan vara högre kvalitet.

### Negativa erfarenheter

Då ett stort antal bibliotek använts för att skapa applikationen krävdes mycket läsning av dokumentation, det tog lite väl lång tid och ofta var det inte förens i slutet av projekttiden som jag faktiskt kunde skriva någon kod. Om jag spenderat mindre tid på att läsa dokumentation och använt bibliotek jag är mer van vid kanske projektet hade blivit bättre. Användandet av NanoHTTPD var även lite av en käpp i hjulet, då det är en webbserver på mycket låg nivå och som saknar fullständig dokumentation. På grund av detta lyckades jag inte förstå mig på hur POST-requests fungerar, och behövde därför skriva en dålig GET-lösning som använde osäkra och okrypterade system för att skicka data. I framtiden kan det vara smartare att använda något som t.ex Java Servlets som webb-server istället för en mindre dokumenterad lösning.

### Sammanfattning

Loggboken har varit ett förvånandsvärt lärorikt projekt för mig, jag har lärt mig mycket om de bibliotek jag valt att använda, speciellt databas-lösningen (som var betydligt mer praktisk än jag tidigare trodde). I slutändan blev gränssnittet inte helt klart, och det skulle kunna uppgraderas massivt. Det skulle även vara bra att byta ut NanoHTTPD mot något mer praktiskt, NanoHTTPD är främst skapat för att skapa optimerade webbservrar på Android, och är det finns säkerligen bättre alternativ till mer kraftfulla PC-system. Det hade nog varit smartare att göra mer research innan projektet, och hittat en mängd bibliotek som jag faktiskt vill använda, snarare än bibliotek som löser de individuella problem jag har.

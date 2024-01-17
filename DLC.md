## Analyseren

Voor de leertaak "i-love-web-app" begon ik met het zoeken van inspiratie op Dribbble. Dit leverde ideeën op voor mijn blogcontent, zoals het zelf posten van een blog. Deze toevoeging vond ik waardevol omdat het mijn ervaring met een headless CMS vergroot.

**Keuze Techstack**

Aangezien we al met SvelteKit werken, wilde ik een ander framework leren. Na presentaties bij "justify-your-tech-stack" koos ik voor Nuxt, geïnspireerd door Tolga's presentatie en zijn codevoorbeelden. Als headless CMS koos ik voor Hygraph. 

## Ontwerpen

**Schetsen**

In de ontwerpfase begon ik met het schetsen van mijn web-app op papier, beginnend met de homepagina en doorgaand naar een overzichtspagina. Ik maakte ook een snelle, simpele schets van een detailpagina.

- Homepagina "I Love Web" 

![homepage-schets-iloveweb](https://github.com/rosahoffer/i-love-web-app/assets/112861375/0cd4b3c7-6354-43d4-8de3-6578c627b955)


- Overzichtspagina "All Posts"

![allposts-schets-iloveweb](https://github.com/rosahoffer/i-love-web-app/assets/112861375/8464f5ec-bbb4-44d0-881b-9ef2b354d942)


- Detailpagina "Blog Informatie"

![detailpage-schets-iloveweb](https://github.com/rosahoffer/i-love-web-app/assets/112861375/cef5c3da-7724-4210-a445-c276b0e3ae7e)

**Digitale schetsen**

Na het schetsen op papier werkte ik mijn ontwerpen uit in Figma. Hier keek ik naar het kleurenpalet, de typografie en vormgeving van alle pagina's.

- Figma ontwerpen

<img width="800" alt="Schermafbeelding 2023-11-20 om 15 58 07" src="https://github.com/rosahoffer/i-love-web-app/assets/112861375/c406a4a2-8491-4643-9fc1-3871e13e5ff3">


Wil je het complete Figma-bestand bekijken? [Klik dan hier.](https://www.figma.com/file/g8YwRAE97bq1IgGH7JDsEL?node-id=0:1&locale=en&type=design)

**Breakdown Schetsen**

Om het makkelijker te maken in de bouwfase maakte ik breakdownschetsen van mijn ontwerpen. Hierin keek ik naar de HTML, CSS en JavaScript attributen die ik zou moeten gebruiken.

- Homepage breakdown: 

<img width="800" alt="Schermafbeelding 2023-11-17 om 17 13 18" src="https://github.com/rosahoffer/i-love-web-app/assets/112861375/697a50cd-c5bf-48af-96a3-d5509e53eabc">

- Create a Blog breakdown:


## Bouwen

**Homepage Grid**

Voor de ontwikkeling van de homepage van mijn blogwebsite moest ik gebruikmaken van een grid-layout, iets wat nieuw voor me was. Ik had altijd gewerkt met `display: flex`. Om hiermee om te gaan, ging ik op zoek op internet naar de beste aanpak. Tijdens mijn zoektocht ontdekte ik een handige website genaamd [CSS Grid Generator](https://cssgrid-generator.netlify.app/). Hier kon ik mijn homepage naar wens indelen, en de bijbehorende code werd automatisch gegenereerd.

**Figma Ontwerp**

In mijn Figma-ontwerp heb ik een grid-layout schets gemaakt. Deze schets diende als een nuttig hulpmiddel om te begrijpen wat ik nodig had voor mijn grid-layout. Hieronder zie je een voorbeeld:

<img width="700" alt="Schermafbeelding 2024-01-11 om 21 40 51" src="https://github.com/rosahoffer/i-love-web-app/assets/112861375/616537a7-6deb-4990-8953-825f0f209107">

**CSS-code van mijn grid-layout**

```css
.grid-contain {
    display: grid;
    grid-template-columns: 2fr 1fr;
    grid-template-rows: repeat(2, 0.5fr) 0.2fr 1fr;
    grid-column-gap: 20px;
    grid-row-gap: 0px;
}

.heading-title-contain { grid-area: 1 / 1 / 2 / 2; }
.blog-post { grid-area: 2 / 1 / 5 / 2; }
.button-all-posts-contain { grid-area: 4 / 2 / 5 / 3; }
.separator-contain { grid-area: 3 / 2 / 4 / 3; }
.create-blog-button { grid-area: 1 / 2 / 3 / 3; }

```
_Benieuwd naar het eindresultaat? Bekijk [hier](https://i-love-web-app-gamma.vercel.app/) de homepage_

**Delen met Ralph**

Ik vond deze website zo handig dat ik het deelde met mijn klasgenoot, Ralph. Ik zei: "Hey, heb je dit gezien? Het werkt geweldig als je een aangepaste grid-layout wilt bouwen! Je deelt gewoon je lay-out in, en vervolgens genereert het de benodigde code. Echt handig!" Ralph vond dit ook erg nuttig en gaf me meteen een tip over het gebruik van view heights. Hij stuurde me hier informatie over, die je kunt bekijken in ons Teams-gesprek:

<img width="700" alt="Schermafbeelding 2024-01-10 om 12 15 51" src="https://github.com/rosahoffer/i-love-web-app/assets/112861375/35b6b7f6-57e5-48e4-8343-6434c81db790">

---

## Integreren

In de integratiefase heb ik met zorgvuldige stappen en overwegingen mijn blogwebsite naar een succesvolle implementatie geleid. Hieronder de belangrijkste aspecten van dit proces:

**Keuze voor Vercel**

In deze fase koos ik bewust voor Vercel als het deploymentplatform voor mijn blogwebsite. De beslissing was gebaseerd op de gebruiksvriendelijke interface, snelle deployment-mogelijkheden en automatiseringsopties die Vercel biedt. Deze keuze heeft bijgedragen aan een efficiënt ontwikkelingsproces en moeiteloze updates.

**Huidige Status van de Website**

Op dit moment is mijn blog gemarkeerd als "Ready", wat betekent dat alle systemen naar behoren functioneren. Ik ben trots op de bereikte responsive design-implementatie, waardoor mijn blog toegankelijk is op diverse apparaten en schermformaten.

<img width="800" alt="Schermafbeelding 2024-01-17 om 15 28 29" src="https://github.com/rosahoffer/i-love-web-app/assets/112861375/6877c3ac-ef7b-4b53-91a9-b35ae25b54f5">


## Testen

# 🚀 Gegevens Versturen van Een Formulier naar Hygraph met Nuxt

## Inleiding
In deze documentatie wordt het proces beschreven om een reactieformulier te bouwen dat gegevens verzendt naar Hygraph met behulp van Nuxt.js.

Voor een visuele weergave van het eindresultaat, bekijk de volgende video: 

[Eindresultaat Video](https://github.com/rosahoffer/i-love-web-app/assets/112861375/afe9fb0a-da69-4b83-bcaf-59d628f61998)

## 🎬 Nieuwe Toevoeging aan Mijn Blog
Al geruime tijd wilde ik een integratie ontwikkelen om blogposts te maken via mijn eigen blogwebsite. Vorig jaar speelde dit idee al in mijn hoofd, maar ik miste toen nog de nodige kennis. Onlangs, bijna een jaar later, stuitte ik toevallig op de website van Hygraph en zag ik de sectie "mutations". Dat wekte mijn interesse op, omdat ik me nog goed herinnerde hoe ik worstelde met dat aspect. Ik besloot me er opnieuw in te verdiepen en kreeg al snel zin om ermee aan de slag te gaan. Het idee van het maken van een blogpost liet ik even rusten vanwege de complexiteit van het uploaden en verzenden van bestanden. In plaats daarvan begon ik met het bouwen van een reactieformulier voor mijn blog.

### 📝 Reactieformulier
Mijn doel was om een formulier te creëren waarmee bezoekers reacties konden achterlaten op mijn blog. Deze gegevens wilde ik vervolgens naar mijn CMS Hygraph sturen als DRAFT, zodat ik ze zelf kon publiceren en op mijn website kon tonen, waardoor ik de controle behoud over mijn blogwebsite.

### 🏗️ Opzetten Schema Structuur in Hygraph
Ik heb uitgebreid de documentatie over mutations in Hygraph doorgenomen, zoals te vinden op [Hygraph API Mutations](https://hygraph.com/docs/api-reference/content-api/mutations), en andere relevante documenten. Zonder deze documentatie zou ik waarschijnlijk niet zover zijn gekomen!

Vervolgens heb ik een nieuw model genaamd "Comment" aangemaakt in mijn CMS, met de volgende velden:
- Naam (eenregelige tekst)
- E-mail (eenregelige tekst)
- Reactie (meerdere regels tekst)

Zie hieronder een voorbeeld van mijn schema:

![Schema Structuur](https://github.com/rosahoffer/i-love-web-app/assets/112861375/92df9692-ddc9-4fac-b36b-2727cc397466)

Daarna heb ik een toegangstoken aangemaakt in de API-toegangsopties van mijn CMS. Deze token was nodig om gegevens vanuit een formulier te verzenden.

Zie hier een screenshot van mijn token:

![Access Token Screenshot](https://github.com/rosahoffer/i-love-web-app/assets/112861375/db66746d-17fa-47de-991c-b0574192a37f)

### 📋 Formulier Maken
Nadat het CMS-gedeelte was afgerond en alles was ingesteld, heb ik bij het bouwen van het formulier dat gegevens naar Hygraph stuurt met Nuxt.js, rekening gehouden met verschillende aspecten die de functionaliteit, bruikbaarheid en betrouwbaarheid van het formulier waarborgen. Hier zijn enkele belangrijke punten en overwegingen:

### 1. Gebruik van State Management:
- **data()**: Ik gebruik een data-object om de status van het formulier en bijbehorende informatie op te slaan. Hieronder vallen de daadwerkelijke formuliergegevens (`formData`), de status van de inzending (`isSubmitting`), eventuele fouten tijdens de inzending (`submissionError`), en een succesmelding (`submissionSuccess`).

### 2. Formulier Validatie en Verificatie:
- **v-model**: Elk invoerveld in het formulier maakt gebruik van `v-model` om de data-binding te verzorgen, waardoor de invoergegevens altijd up-to-date zijn met de component state.
- **required attributen**: Ik heb de `required` attributen toegevoegd aan alle velden, zodat de gebruiker alle vereiste velden moet invullen voordat het formulier kan worden ingediend.

### 3. Asynchrone Formulier Inzending:
- **async submitForm() methode**: De `submitForm` methode is asynchroon en maakt gebruik van `fetch` om de gegevens naar de Hygraph API te sturen, wat zorgt voor een niet-blokkerende gebruikerservaring.
- **isSubmitting**: Ik gebruik een boolean om de toestand van de inzending bij te houden, wat handig is voor het tonen van een laadindicator en het voorkomen van meerdere inzendingen.

### 4. Error Handling en Gebruikersfeedback:
- **Error Handling**: In de `submitForm` methode controleer ik zowel op `response.ok` als gebruik ik een `try-catch` block om fouten af te handelen, waardoor de gebruiker geïnformeerd wordt als er iets misgaat.
- **submissionError en submissionSuccess**: Deze worden gebruikt om de gebruiker feedback te geven over de status van de formulierinzending.

### 5. Gebruik van API's:
- **fetch met POST methode**: De fetch-aanroep stuurt een POST-verzoek naar de Hygraph API, waarbij ik de benodigde headers en body meegeef, wat laat zien dat ik bekend ben met het werken met API's en het verzenden van JSON-geformatteerde gegevens.

### 6. Gebruikersinterface en Ervaring:
- **Laadindicator**: Tijdens het indienen van het formulier wordt een laadindicator (`loading-section`) getoond, wat de gebruiker informeert dat de inzending wordt verwerkt.
- **Toegankelijkheid (ARIA attributen)**: Ik heb ARIA-labels toegevoegd aan de invoervelden om de toegankelijkheid voor gebruikers met een screen reader te verbeteren.

### 7. Modulaire en Schone Code:
- **Component-based structuur**: De code is netjes georganiseerd in een component met duidelijke methoden en data eigenschappen, wat zorgt voor leesbaarheid en onderhoudbaarheid.

### 🛠️ Formulier Verzenden met GraphQL
Wil je mijn code bekijken? Hier is een voorbeeld van de code die ik heb gebruikt:

```javascript
<script>
export default {
  data() {
    return {
      // Formuliergegevens
      formData: {
        name: '',
        email: '',
        comment: ''
      },
      // Boolean om te controleren of het formulier wordt verzonden
      isSubmitting: false,
      // Variabele om eventuele foutmeldingen bij te houden
      submissionError: null,
      // Boolean om aan te geven of het formulier succesvol is verzonden
      submissionSuccess: false
    }
  },
  methods: {
    // Functie om het formulier te verzenden
    async submitForm() {
      // Zet isSubmitting op true om aan te geven dat het formulier wordt verzonden
      this.isSubmitting = true;
      try {
        // Probeer het formulier te verzenden via een fetch-verzoek
        const response = await fetch('https://api-eu-west-2.hygraph.com/v2/clpceledoaa4y01unccm36p1r/master', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'Authorization': 'Bearer API-TOKEN'
          },
          // Verzend de formuliergegevens als JSON
          body: JSON.stringify({
            query: `
            mutation MyMutation {
              createComment(data: {
                name: "${this.formData.name}",
                email: "${this.formData.email}",
                comment: "${this.formData.comment}"
              }) {
                id
                name
                email
                comment
              }
            }`,
            variables: {
              data: this.formData
            }
          })
        });

        // Controleer of het verzoek succesvol was
        if (response.ok) {
          // Als het verzoek succesvol was, verwerk de ontvangen gegevens
          const responseData = await response.json();
          console.log('Formulier verzonden:', responseData.data.createComment);
          // Zet submissionSuccess op true om aan te geven dat het verzenden succesvol was
          this.submissionSuccess = true;
          // Reset het formulier
          this.resetForm();
          // Zet isSubmitting op false na 2 seconden
          setTimeout(() => {
            this.isSubmitting = false;
          }, 2000);
        } else {
          // Als er een fout optrad bij het verzenden, log de foutmelding
          console.error('Fout bij het verzenden van het formulier:', response.statusText);
          console.log('Response status code:', response.status);
          // Zet submissionError om de foutmelding weer te geven
          this.submissionError = response.statusText;
        }
      } catch (error) {
        // Als er een fout optrad bij het verzenden, log de foutmelding
        console.error('Fout bij het verzenden van het formulier:', error);
        // Zet submissionError om de foutmelding weer te geven
        this.submissionError = 'Er is een fout opgetreden bij het verzenden van het formulier.';
      } finally {
        // Zet isSubmitting op false, ongeacht of het verzenden gelukt is of niet
        this.isSubmitting = false;
      }
    },
    // Functie om het formulier te resetten
    resetForm() {
      this.formData.name = '';
      this.formData.email = '';
      this.formData.comment = '';
    }
  }
}
</script>
```

Wil je meer zien? Bekijk mijn hele code in mijn repository: [Github Repository](https://github.com/rosahoffer/i-love-web-app)

## 💡 Problemen
Hoewel het leuk was om dit reactieformulier te maken, kostte het aardig wat tijd en moeite. Ik kwam problemen tegen bij het verzenden van het formulier en worstelde met mijn toegangstoken omdat ik niet de juiste rechten had ingesteld. Maar gelukkig heb ik dit zelf opgelost na wat eigen onderzoek en inspanning. Ik ben best trots op het uiteindelijke resultaat!

## 🌟 Delen op mijn Blog
Ik was zo enthousiast om te delen wat ik had bereikt, omdat het iets was waar ik al een tijd naar had uitgekeken. Daarom besloot ik een blogartikel te schrijven over mijn ervaring. Ook is het handig voor mezelf voor toekomstig gebruik, mocht ik het nog eens nodig hebben. Ik heb het volledige stappenplan gedocumenteerd in het blogartikel en online gezet. Hier is een voorbeeld van het artikel:

![Blog Artikel Afbeelding](https://github.com/rosahoffer/i-love-web-app/assets/112861375/f1a92a94-4f10-40db-b0b3-2f84de39066a)

Ben je benieuwd naar het artikel? Lees het hier: [Blogartikel](https://i-love-web-app-gamma.vercel.app/gegevens-versturen-van-een-formulier-naar-hygraph-met-nuxt)

## 📚 Conclusie
Al met al ben ik enorm blij met de totstandkoming van dit reactieformulier. Het was een uitdaging, maar het eindresultaat mag er zijn. Ik heb niet alleen mijn technische vaardigheden verbeterd, maar ik heb ook iets waardevols toegevoegd aan mijn blogwebsite. Dit toont aan dat met toewijding en doorzettingsvermogen, zelfs complexe taken behaald kunnen worden. Ik kijk uit naar verdere ontwikkelingen en uitdagingen in de toekomst!



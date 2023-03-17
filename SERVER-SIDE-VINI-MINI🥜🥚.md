# Analyseren 🔎
**Opdracht📋**

Deze sprint werken we aan een server-side website ontwerpen en ontwikkelen voor opdrachtgever Vini Mini 🥜

>**Userstory**
`#23 Als ouder wil ik een overzicht zien van alle voedingssupplement producten, 
zodat ik kan achterhalen of er een geschikt product voor mijn Vini Mini bij zit.`

Vini Mini wilt graag een duidelijk overzicht van hun producten. Vini Mini producten staan nu niet heel duidelijk aangegeven op hun website. De bedoeling is dat het voor de klant heel gemakkelijk gaat zijn om te zien wat Vini Mini allemaal aanbied en er gemakkelijk een aankoop gedaan kan worden en daar heb ik mijn gefocust deze sprint.

**Maandag 06-03-2023 🗓️**

Maandag 6 maart begin van de sprint hebben we samen met Koop de opdracht doorgenomen nog aan de Miro bord gewerkt en meer uitleg gekregen over de opdracht.

>https://miro.com/app/board/uXjVPiPejQ8=/
<img width="964" alt="Schermafbeelding 2023-03-16 om 10 22 03" src="https://user-images.githubusercontent.com/112856019/225572162-f2a9471d-00c9-47b3-957d-e3820ae97216.png">

# Debriefing 📝

Ik heb al in semester 1 (sprint 2: the client case) een debriefing geschreven voor de opdrachtgevers. Deze debriefing heb ik samen met Roelie, Daan en Rick geschreven dus die hoefde ik niet opnieuw te schrijven.

>https://icthva-my.sharepoint.com/:b:/r/personal/zenit_araya_hva_nl/Documents/Chatbestanden%20van%20Microsoft%20Teams/debriefing%20squad%20c%20rick%20daan%20roellie%20zenit.pdf?csf=1&web=1&e=TcGKlR

<img width="429" alt="Schermafbeelding 2023-03-15 om 20 39 18" src="https://user-images.githubusercontent.com/112856019/225424840-2fbdc792-bf78-457a-8346-f7908a72a4e0.png">


<img width="409" alt="Schermafbeelding 2023-03-15 om 20 40 55" src="https://user-images.githubusercontent.com/112856019/225424524-cb7f201e-a07a-48c1-8ab6-955bc923fe0a.png">

# Ontwerpen 🎨
Ik ben begonnen met een basis schets en daarna heb ik de elementen erbij toegevoegd zodat het ook mijn kan helpen met coderen.
Mijn idee dat ik wil maken is een homepage met allergenen.

<img width="558" alt="Schermafbeelding 2023-03-17 om 10 02 17" src="https://user-images.githubusercontent.com/112856019/225859780-3cfc6a43-b853-4bfe-bb37-fa079a65a25a.png">

# Bouwen 👩🏾‍💻
### Node, Express en Ejs 

Ik heb een overzichtpagina gemaakt waaar de allergene eerst staan in categorien en als je op één allergene klik zie je op de detailpagina voedingsupllimenten die van de allergeen horen.

**Overzichtpagina van de allergenen**
```ejs
<%- include('./partials/head.ejs') %>

<div class="grid-container">
<h1>De Allergenen</h1>
    <% categories.forEach(category => { %>
        <a class="article-a" href="/<%= category.titel %>">
            <article> 
                <h2><%= category.titel %></h2>
                <img class="article-img" src="/<%=category.titel%>.png" alt="Allergenen icons">
            </article>
        </a>
    <% }); %>
</div>

<%- include('./partials/footer.ejs') %>
```

**De detailpagina van de allergenen**


```ejs
<%- include('./partials/head.ejs') %>

<div class="grid-container">
   

        <% producten.forEach(product => { %>
            <% if(product.categorie.titel === "Pinda") { %>   
                <article>
                    <h2><%= product.titel %></h2>
                    <% if(product.titel === "Pinda presentje") { %>   
                        <img class="article-img" src="/Pinda-presentje.png" alt="Pinda presentje">
                    <% } else if(product.titel === "Mijn eerste pinda in 3 stappen") { %>   
                        <img class="article-img" src="/Pinda-in-3-stappen.png" alt="Pinda in 3 stappen">
            <% } else if(product.titel === "Mijn eerste pinda in 6 stappen") { %> 
                <img class="article-img" src="/Pinda-in-6-stappen.png" alt="Pinda in 6 stappen">
                <% } else if(product.titel === "Pinda Opvolgkit") { %> 
                    <img class="article-img" src="/Pinda-opvolgkit.png" alt="Pinda opvolgkit">
            <% } %>
                <span class="product-price">
                    € <%= product.prijs %>
                    <a href="#"><i class="fa fa-shopping-cart"></i></a>
                </span>
                </article>
            <% } %>   
        <% }); %>
 
</div>



<%- include('./partials/footer.ejs') %>
```

**API opgehaald van Vini Mini**
**Route gemaakt voor de producten en categorie index.ejs**
```node
import express from 'express'

// basis  url voor de api
const url = 'https://api.vinimini.fdnd.nl/api/v1'

// Maak een nieuwe express app
const app = express()

// Stel in hoe we express gebruiken
app.set('view engine', 'ejs')
app.set('views', './views')
app.use(express.static('public'))

// Maak een route voor de index
app.get('/', (request, response) => {
  let categoriesUrl = url + '/categories'

  fetchJson(categoriesUrl).then((data) => {
    response.render('index', data)
  })
})
// Overzichtspagina
app.get('/producten', (request, response) => {
    let productenUrl = url + '/producten'
    
    fetchJson(productenUrl).then((data) => {
      response.render('producten', data)
    })
  })
// basis url van de api, /producten
app.get('/Ei', async (request, response) => {
    let productenUrl = url + '/producten'
  
    await fetchJson(productenUrl).then((data) => {
      response.render('Ei', data )
    })
  })
```

Vini Mini heeft op dit moment alleen voedingssupplementen voor pinda en ei hun doel als bedrijf zijnde is wel voor elke allergeen een voedingssupplementen hebben. Ik heb alvast request route gemaakt voor de allergenen waar ze nog geen voedingssupplementen hebben en die staan er zo in in mijn index.js.

```node
// allergenen zonder inhoud 
app.get('/Amandel', (request, response) => {
    response.render('Amandel')
  })
  
  app.get('/Schelp', (request, response) => {
    response.render('Schelp')
  })
  
  app.get('/Soja', (request, response) => {
    response.render('Soja')
  })
```

Omdat er geen fetch route is voor de allergenen om de data te halen heb je als je op een allergeen klikt naast pinda of ei een afbeelding met "oeps, product bestaat niet" 
```ejs
<div class="grid-container">
   
    <article>
        <h2>Oepss! Dit product bestaat nog niet.</h2>
        <img class="article-img" src="/oeps.jpg" alt="oeps">
    </article>
 
</div>
```  
<img width="397" alt="Schermafbeelding 2023-03-16 om 12 43 06" src="https://user-images.githubusercontent.com/112856019/225606644-e11f4293-a2ef-4542-8a34-ba5819c2c3e1.png">


# Integreren 🖊️
Mijn website staat live op Cyclic:
>https://puce-tired-bonobo.cyclic.app

<img width="376" alt="Schermafbeelding 2023-03-15 om 14 24 38" src="https://user-images.githubusercontent.com/112856019/225607531-1f4411f7-f788-478f-90ae-8557a91cbea7.png">

# Testen 🧪

Ik heb een lighthouse test gedaan de resultaat was 79%.
Ik heb alt tag toegevoegd bij foto's die ontbreekt.
Daarna heb ik weer lighthouse test gedaan en de resultaat is 92% niet 100% omdat de kleuren van Vini Mini niet accessibel zijn.

***

<img width="350" alt="Schermafbeelding 2023-03-15 om 11 46 32" src="https://user-images.githubusercontent.com/112856019/225286372-ff9b4de6-a82f-4005-9a72-ca5d26e66c71.png">

<img width="659" alt="Schermafbeelding 2023-03-15 om 11 48 17" src="https://user-images.githubusercontent.com/112856019/225286843-9c1c3a39-6d73-4db8-a034-d259e5f34275.png">

***

# Issues⚙️

Mijn website is in mijn ogen niet perfect of eigelijk klaar omdat hij is niet responsive is ik heb ook geen mobiele/tablet versie van mijn website maar het is een punt waar ik veder mee ga werken in de volgende sprint.

# Code Design review🗣️
### Vrijdag 10-03-2023 🗓️
Vrijdag hebben we code/desgin review gedaan je presenteer je werkt en je medestudenten schrijven issues op je werk.

Ik heb elke issues een label gegeven zodat het voor mijn overzichtelijk is welke issues ik moet verbeteren of moet aanpassen.
> https://github.com/zenitba/server-side-rendering/issues


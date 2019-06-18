

# NPM
_[wikipedia npm](https://en.wikipedia.org/wiki/Npm_(software))_


**Node Package Manager**
 
NPM is de grootse plek waar je allerlei pakketten kan instaleren en implementeren in jouw projecten. Dit zijn Javascript code die andere programmeurs hebben geschreven om je te helpen met projecten. De code vergt minder tijd en je kan het zo aanpassen hoe jij het wilt. Alle pakketten die geïnstalleerd worden moeten ook in de server aangezet worden door het te “require” in de server.js.

## Gedownloadde npm packages


> [Express](https://expressjs.com/) in combinatie met Node zorgt ervoor dat je een server kan draaien op je laptop.

> [Dotenv](https://www.npmjs.com/package/dotenv) bevat settings  informatie met betreft de database (mongodb)

> [Slug](https://www.npmjs.com/package/slug) maat 'strings' URL veilig.

> [Bodyparser](https://www.npmjs.com/package/body-parser) geeft de content terug in de body van de html

> [Multer](https://www.npmjs.com/package/multer) geeft de mogelijkheid om _files_ te sturen in de _upload_ map.

> [Array-find](https://www.npmjs.com/package/array-find) vind de index van een array en geeft het terug.

> [MongoDB](https://www.mongodb.com/) de database je opslaat, ophaalt en verwijderd.

> [Mongoose](https://www.npmjs.com/package/mongoose)


## Terminal

Dit project draait om het POST en Request. Om dit na te boosten wil je op een lokale manier te werk gaan. Via de terminal kan je een server aanzetten maar wel met de bepaalde installatie zoals express.
Ik heb de terminal een klein beetje aangepast naar wat mij leuk lijkt om elke keer te zien als ik het opende. Super simpel maar effectief
![Imgur](https://i.imgur.com/akcSmLd.png)

## Templating

Na de statische website was het tijd om de website dynamisch te maken. Dynamisch betekent bepaalde data die opgeslagen worden en opgehaald, in een html website plaatsen waardoor de website persoonlijker gemaakt kan worden.
Deze template zijn in verschillende soorten en maten maar ik heb gekozen voor EJS (embeded javascript). Dit lijkt het meest op de standaard html en heeft een fijnere workflow voor mijn gevoel.
Enige verschil is dat je javascript toevoeged met . **<% code here %>**
```html
<div class="user-prof">
    <div class="prof-cont">
      <% if (data.profilePic) { %>
      <img src="<%= data.profilePic %>" alt="img">
      <% } %>
    </div>
    <div><a href="/update">edit</a></div>
    <div><a href="/logout">log out</a></div>
  </div>

```

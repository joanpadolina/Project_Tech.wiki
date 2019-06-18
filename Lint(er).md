# Linter

> Lint of linter is een tool die gebruikt kan worden om bepaalde codes te analyseren. Het wordt vaak gebruikt zodat veel voorkomende dingen gestructureerd worden behandeld waardoor je je energie in het coderen kan stoppen.

In principe werken alle linters hetzelfde. Het helpt je op weg om kleine fouten te restoreren waardoor je daar niet veel aandacht aan hoeft te besteden. Maar elke tool heeft verschillende instellingen waardoor het weer anders reageert op verschillenden codes.
Hier gaat het om de niveau van de code: beginner,  intermediate of geavanceerd. 

![JSLint](https://i.imgur.com/ZYq6Lud.gif)

Jslint is vooral bedoel voor beginners die niks in de instellingen hoeft te veranderen. Alles is dan voorgemaakt voor jou en kan je zo beginnen met coderen. Dit is wel de basis van JS en wat ik al vermelde je kan niks uitzetten qua instellingen. Dit is dus een voordeel en een nadeel.  Op [JSLint](https://www.jslint.com/help.html) kan je de documentatie lezen. 
![JSLint docu](https://i.imgur.com/Q41U8oO.png)

Hier wordt uitgelegd hoe je gebruik kan maken van de linter. Als je meer geadvanceerd ben is JSLint niet de juiste tool voor jou omdat je regels niet kan toevoegen en er is een limiet in de configuraties. In de documentatie staat dat het grote ES6 code zien en herken maar dat betekent niet dat ie alles zou herkennen. Voor mensen die volledig ES6 gebruiken is JSLint niet hand om te gebruiken.


![JSHint](https://i.imgur.com/Qeb2ApQ.png)

JSHint is voor mensen die al wat verder zijn dan de beginnend. Hier kan je iets meer wijzigen en toevoegen dan JSLint. De documentatie op [JSHint](https://jshint.com/docs/) is wat meer leesbaar dan JSlint en lijkt ook meer up-to-date te zijn. 
![JSHint docu](https://i.imgur.com/v47U7qJ.png)
Er wordt meer uitgelegd in de gebruik van deze linter en zo te lezen kan het makkelijk in editors geimplemteerd worden. 
De instelling bij JSHint is meer te configureren en kan grote projecten makkelijker aan. Deze linter ondersteunt ook de basis van ES6 en veel bibliotheken waaronder jQuery en NodeJS.
Hoewel JSHint meer stricter kan zijn in het controleren, je kan nogsteeds geen eigen regels aanmaken.

![ESLint](https://i.imgur.com/IyhWeMA.png)

Als laatste voor mensen die geadviseerd werken is ESLint de beste keuze. Hiermee kan je zelf regels toevoegen waardoor het makkelijker te bereiken is voor codeurs. Het is een stuk overzichtelijker omdat je altijd weet welke regels een error veroorzaakt. 
De documentatie op [ESLint](https://eslint.org/docs/user-guide/getting-started) zit tussen de documentatie van JSLint (mehh) en JSLint (wel oké). 
![ESLint docu](https://i.imgur.com/ceofjwA.png)
Je kan er heel wat uithalen als het draait om de functionaliteit maar veel wijzer wordt je er misschien niet van. Laatst toegevoegde blog is negen juni waardoor dat wel goed onderhouden en dus vertrouwelijk is. Maar als je minder ver bent in code is ESlint moeilijk te volgen omdat het veel informatie is in één keer. Als je vooral bezig bent met ES6 is ESLint aan te raden omdat het de beste ondersteuning geeft ervoor.

## Conclusie

Ik zit tussen JSHint en ESlint te twijfelen omdat ESLint te gevorderd is voor mijn doen. JSHint is basic en kan daar misschien wat mee maar ESLint wordt gebruikt door bijna iedereen en dat zou misschien met het team project botsen met elkaar.
Voor dit Project ga ik gebruik maken van ESL-Lint omdat dit mij is aangeraden en daarom verder in wil verdiepen. Het is vooral handig vanwege de modificatie die je kan doen en omdat het goed wordt onderhouden. Daarnaast is ESL-Lint het meest gedownloade linter van de linters met 7,081,510 wekelijkse downloads.
Om de linter te gebruiken op Atom heb je een nieuwe bestand nodig genaamd **.eslintrc**. Hierin plaats je de regels die wilt dat eslint uitvoert. Voor de gemakkelijkheid heb ik de standaar gepakt van ESlint en dat is:
```
{
"extends": "eslint:recommended"
}
```

![npm](https://i.imgur.com/sCJTyzp.png)

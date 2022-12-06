# Angular termen uitgelegd (kort)

Angular is een framework voor het maken van webapplicaties. Het wordt gebruikt om complexe front-end functionaliteit te implementeren in webapplicaties. Er zijn een aantal termen die vaak voorkomen in het gebruik van Angular, en hier zijn enkele van de meest voorkomende:

- **AngularJS**: Dit is de oorspronkelijke versie van Angular, die werd uitgebracht in 2010. AngularJS is een JavaScript-framework dat is ontworpen om webapplicaties te ontwikkelen die dynamisch en interactief zijn.

- **Angular**: Dit is de huidige versie van Angular, die werd uitgebracht in 2016. Het is een opzettelijk herbouwd framework dat veel van de beperkingen en problemen van AngularJS heeft opgelost.

- **TypeScript**: Dit is een programmeertaal die is gebaseerd op JavaScript en die compatibel is met Angular. TypeScript voegt extra functies en functionaliteit toe aan JavaScript en maakt het makkelijker om complexe, grote applicaties te ontwikkelen.

- **Components**: In Angular zijn components de bouwstenen van een applicatie. Een component is een zelfstandig onderdeel van een app dat een bepaalde taak uitvoert, zoals het weergeven van een lijst met items of het ontvangen van gebruikersinvoer.

- **Modules**: In Angular zijn modules verzamelingen van components en andere onderdelen die samen een bepaalde functie uitvoeren. Bijvoorbeeld, een module kan een set van components bevatten die samen een formulier weergeven en verwerken.

- **Services**: In Angular zijn services onderdelen van een applicatie die specifieke functies uitvoeren, zoals het ophalen van gegevens van een server of het opslaan van gegevens in een databank. Services zijn onafhankelijk van specifieke components en kunnen door meerdere components tegelijk worden gebruikt.

- **Dependency injection**: Dit is een belangrijk concept in Angular waarbij components afhankelijkheden krijgen toegewezen via een injectie-mechanisme in plaats van dat ze de afhankelijkheden zelf moeten zoeken en instellen. Dit maakt het makkelijker om componenten te testen en te onderhouden en verbetert de algehele architectuur van de applicatie.

- **Directives**: In Angular zijn directives kleine, heruisbaar stukjes code die een specifieke functie uitvoeren, zoals het toevoegen van een klasse of het wijzigen van het gedrag van een HTML-element. Directives kunnen worden gebruikt om de HTML-structuur van een app te manipuleren en om interactie met de gebruiker te implementeren.

- **Routing**: In Angular is routing het proces waarbij de app wordt geconfigureerd om naar verschillende URLs te navigeren en de juiste content weer te geven. Routing maakt het mogelijk om meerdere pagina's te hebben in een app en om de gebruiker naar de juiste pagina te leiden op basis van de URL die hij of zij heeft ingevoerd.

- **Template syntax**: Dit is de syntax die wordt gebruikt om de HTML-structuur van een Angular-app te definiëren en om data en functies te binden aan deze structuur. De template syntax maakt het mogelijk om Angular-concepten, zoals components en directives, te gebruiken in de HTML-markup van de app.

- **Data binding**: Dit is het proces waarbij data wordt gekoppeld aan de HTML-structuur van een Angular-app. Data binding maakt het mogelijk om data te laten reageren op gebruikersinteracties en om data te laten wijzigen wanneer de app-gegevens veranderen.

- **Observables**: In Angular zijn observables speciale objecten die data-streams bevatten die kunnen worden gebruikt om gebruikersinteracties en andere gebeurtenissen te volgen. Observables kunnen worden gekoppeld aan componenten en andere onderdelen van een app en kunnen worden gebruikt om de app te laten reageren op gebeurtenissen.


## Verschil tussen JavaScript en TypeScript

JavaScript is een dynamische programmeertaal die wordt gebruikt om interactieve webapplicaties te bouwen. Hier is een kort voorbeeld van JavaScript-code:

```javascript
// Dit is een JavaScript-functie die een tekstbericht weergeeft
function showMessage(message) {
  alert(message);
}

// Dit is een JavaScript-object dat gegevens bevat over een gebruiker
const user = {
  name: 'John Doe',
  age: 32
};
```

TypeScript is een programmeertaal die is gebaseerd op JavaScript en die extra functies en functionaliteit biedt. Hier is hetzelfde voorbeeld, geschreven in TypeScript:

```javascript
// Dit is een TypeScript-functie die een tekstbericht weergeeft
function showMessage(message: string) {
  alert(message);
}

// Dit is een TypeScript-object dat gegevens bevat over een gebruiker
const user: { name: string, age: number } = {
  name: 'John Doe',
  age: 32
};
```
In TypeScript worden de type-annotaties gebruikt om de gegevenstypes van functieparameters en variabelen te specificeren. Dit maakt het makkelijker om de code te lezen en te begrijpen en helpt om fouten te voorkomen tijdens het compileren van de code.```

## Dependency injection
Dependency injection is een belangrijk concept in Angular waarbij components afhankelijkheden krijgen toegewezen via een injectie-mechanisme in plaats van dat ze de afhankelijkheden zelf moeten zoeken en instellen. Dit maakt het makkelijker om componenten te testen en te onderhouden en verbetert de algehele architectuur van de applicatie.

Om dependency injection te gebruiken in Angular, moet je eerst een service maken die een specifieke taak uitvoert. Bijvoorbeeld, hier is een service die gegevens ophaalt van een server en deze teruggeeft aan de caller:

```javascript
// Dit is een Angular-service die gegevens ophaalt van een server
@Injectable({
  providedIn: 'root'
})
export class DataService {
  // Deze functie haalt gegevens op van een server en geeft deze terug
  getData(): Observable<any> {
    // Stel een HTTP-request samen en stuur deze naar de server
    return this.http.get('http://example.com/data');
  }
}
```
Nadat de service is gemaakt, kun je deze gebruiken in een component door de service in te injecteren via de constructor van de component. Bijvoorbeeld:

```javascript
// Dit is een Angular-component dat gegevens ophaalt van een server via een service
@Component({
  selector: 'app-data-display',
  template: `
    <div *ngIf="data">
      {{ data }}
    </div>
  `
})
export class DataDisplayComponent {
  data: any;

  constructor(private dataService: DataService) {}

  ngOnInit() {
    // Haal gegevens op van de server via de service en sla deze op in de component
    this.dataService.getData().subscribe(data => {
      this.data = data;
    });
  }
}
```
In dit voorbeeld wordt de DataService-service geïnjecteerd in de constructor van de DataDisplayComponent-component. De component kan vervolgens gebruikmaken van de service om gegevens op te halen van een server en deze weer te geven aan de gebruiker. Door dependency injection te gebruiken, hoeft de component zich niet druk te maken over hoe de service werkt of hoe de server wordt bereikt; de service is gewoon een afhankelijkheid die de component krijgt toegewezen en die hij kan gebruiken om zijn taak uit te voeren.

## Data binding
Data binding is het proces waarbij data wordt gekoppeld aan de HTML-structuur van een Angular-app. Data binding maakt het mogelijk om data te laten reageren op gebruikersinteracties en om data te laten wijzigen wanneer de app-gegevens veranderen.

Er zijn twee soorten data binding in Angular: interpolation en property binding. Interpolation is de meest eenvoudige manier om data binding te gebruiken en werkt door data te plaatsen tussen dubbele accolades in de HTML-markup van een app. Bijvoorbeeld:

```html
<!-- Dit is een Angular-template met interpolation -->
<p>
  Welkom, {{ user.name }}! Uw gebruikersnaam is {{ user.username }}.
</p>
```

In dit voorbeeld wordt de naam en gebruikersnaam van de gebruiker weergegeven in de HTML-pagina door deze te binden aan de user-objectvariabele in de component. Wanneer de user-variabele verandert, worden de weergegeven gegevens automatisch bijgewerkt om de nieuwe waarden te tonen.

Property binding werkt op een soortgelijke manier, maar gebruikt de []-syntax om data te binden aan eigenschappen van HTML-elementen in plaats van aan de elementen zelf. Bijvoorbeeld:

```html
<!-- Dit is een Angular-template met property binding -->
<input type="text" [value]="userInput">
<button [disabled]="isButtonDisabled">Klik hier</button>
```
In dit voorbeeld wordt de waarde van het userInput-veld gebonden aan de value-eigenschap van het input-element, en de isButtonDisabled-variabele gebonden aan de disabled-eigenschap van de button-element. Wanneer de waarde van de variabelen verandert, worden de elementen automatisch bijgewerkt om de nieuwe waarden weer te geven.



## Observables 
In Angular zijn observables speciale objecten die data-streams bevatten die kunnen worden gebruikt om gebruikersinteracties en andere gebeurtenissen te volgen. Observables kunnen worden gekoppeld aan componenten en andere onderdelen van een app en kunnen worden gebruikt om de app te laten reageren op gebeurtenissen.

Observables zijn nuttig omdat ze asynchrone data-streams kunnen beheren en omdat ze ondersteuning bieden voor operaties zoals filtering, mapping en combineren van data. Bijvoorbeeld, hier is een observable die een getal elke seconde emitteert:

```javascript
// Dit is een observable die elke seconde een getal emitteert
const numbers = interval(1000);

// Abonneer je op de observable om de getallen te ontvangen
numbers.subscribe(number => {
  console.log(number);
});
```
// Dit zou elke seconde een nieuw getal loggen, bijvoorbeeld: 0, 1, 2, 3, 4, etc.
In dit voorbeeld wordt de `interval`-functie gebruikt om een observable te maken die elke seconde een nieuw getal emitteert. Door te abonneren op de observable, kun je de getallen ontvangen en er iets mee doen, zoals ze weergeven in een HTML-pagina of ze opslaan in een database.

Observables zijn ook nuttig voor het afhandelen van gebruikersinteracties, zoals het klikken op een knop of het invoeren van tekst in een veld. Bijvoorbeeld, hier is een observable die gebeurtenissen van een `click`-event afhandelt:

```javascript
// Dit is een observable die gebeurtenissen van een click-event afhandelt
const clicks = fromEvent(document, 'click');

// Abonneer je op de observable om de gebeurtenissen te ontvangen
clicks.subscribe(event => {
  console.log('Er is geklikt op:', event.target);
});
```
// Dit zou loggen waar op het document is geklikt, bijvoorbeeld:
// "Er is geklikt op: HTMLButtonElement" of "Er is geklikt op: HTMLInputElement"
In dit voorbeeld wordt de `fromEvent`-functie gebruikt om een observable te maken die gebeurtenissen van een `click`-event op het hele document afhandelt. Door te abonneren op de observable, kun je de gebeurtenissen ontvangen en er iets mee doen, zoals het uitvoeren van een bepaalde actie of het updaten van de interface.

Observables zijn een belangrijk onderdeel van de Angular-ecosysteem en worden vaak gebruikt om asynchrone gegevens en gebeurtenissen af te handelen. Ze bieden ondersteuning voor veelgebruikte operaties, zoals filtering, mapping en combineren van data, en kunnen gemakkelijk worden gekoppeld aan componenten en andere onderdelen van een app.

Een van de voordelen van observables is dat ze ondersteuning bieden voor het unsubscribe-patroon, waardoor je ervoor kunt zorgen dat observables worden opgeheven wanneer ze niet meer nodig zijn. Dit is belangrijk om te voorkomen dat observables geheugenlekken veroorzaken en om ervoor te zorgen dat de app soepel blijft werken.

Bijvoorbeeld, hier is hoe je een observable kunt unsubscriben in een Angular-component:

```javascript
// Dit is een Angular-component met een observable
@Component({
  selector: 'app-my-component',
  template: `
    <p>De waarde van de observable is: {{ value }}</p>
  `
})
export class MyComponent implements OnInit, OnDestroy {
  value: any;
  private subscription: Subscription;

  constructor(private dataService: DataService) {}

  ngOnInit() {
    // Maak een observable aan en abonneer je erop
    this.subscription = this.dataService.getData().subscribe(value => {
      this.value = value;
    });
  }

  ngOnDestroy() {
    // Unsubscribe van de observable als de component wordt vernietigd
    this.subscription.unsubscribe();
  }
}
```
In dit voorbeeld wordt de observable gemaakt en geabonneerd op in de `ngOnInit`-methode van de component. De `subscription`-variabele wordt gebruikt om de abonnement op te slaan en deze later te unsubscriben in de `ngOnDestroy`-methode. Dit zorgt ervoor dat de observable wordt opgeheven wanneer de component wordt vernietigd, wat helpt om geheugenlekken te voorkomen en de app soepel te laten werken.

## Ga verder
In dit stuk documentatie zijn enkele van de meest voorkomende termen in Angular toegelicht. Angular is een populair framework voor het ontwikkelen van front-end webapplicaties en gebruikt termen zoals modules, components, services, observables, dependency injection en data binding om de app-architectuur en het ontwikkelproces te beheren. Deze termen zijn belangrijk om te begrijpen als je met Angular werkt, omdat ze de basis vormen voor hoe de app werkt en hoe je deze kunt ontwikkelen en onderhouden.

Er zijn nog veel meer termen en concepten die niet in dit stuk documentatie zijn behandeld, maar deze geven wel een goed overzicht van de belangrijkste termen die je tegenkomt wanneer je met Angular werkt. Als je meer wilt leren over Angular en hoe je ermee kunt werken, kun je de officiële Angular-documentatie raadplegen of online tutorials en cursussen volgen om meer te weten te komen over dit populaire framework.

* Officiële Angular-documentatie: https://angular.io/docs
* Online tutorials en cursussen:
  * https://angular.io/tutorial
  * https://www.w3schools.com/angular/
  * https://www.tutorialspoint.com/angular/
  * https://www.udemy.com/courses/search/?q=angular
  * https://www.codecademy.com/learn/learn-angular

Deze links bieden toegang tot meer informatie over Angular en hoe je ermee kunt werken.




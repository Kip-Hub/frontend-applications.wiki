### Week 1

**Maandag 22 november**

Het laatste vak van de tech track begon met een introductiecollege over frameworks, waar ze voor dienen, en wat de voordelen zijn van het gebruik ervan. Tijdens dit vak is het de bedoeling dat we een visualisatie maken, of uitbreiden in in react. Voor mij helemaal nieuw.

Mijn eerste react app heb ik opgezet met de volgende code

```
npx create-react app [naam]
```

Daarna heb ik met toch redelijk wat moeite de connectie met git gemaakt, en de bestanden naar mijn repository gepusht. Vervolgens ben ik begonnen met het maken van simpele components, om daar een beetje mee te oefenen.

```js
// header component
const Header = () => {

    return (
      <header>
        <h1> Header component </h1>
      </header>
    )
}

export default Header

// inladen van component in app.js
<Header></Header>
```

's avonds kwam ik erachter dat ik hetgeen wat ik naar git had gepushed vanaf mijn laptop, thuis niet op mijn pc kon gebruiken omdat er een conflict was tussen verschillende NPM versies. Dit probeerde ik 'even' op te lossen door de verouderde versie van NPM te vervangen met een nieuwe, maar dit lukte totaal niet. Uiteindelijk moest ik de inmiddels corrupte versie van NPM handmatig verwijderen en opnieuw installeren, iets wat achteraf toch wat meer tijd kostte dan ik had gehoopt.

***

**Dinsdag 23 november**

Vannochtend hadden we een eerste live demo van Angelo, over het gebruik van data in react, en een korte uitleg over hooks als useEffect en useState om de state van je variabele te veranderen (ipv de value te reassignen).

Vervolgens ben ik aan de slag gegaan met het fetchen van de data uit de API waar ik  voor heb gekozen. Online heb ik wat voorbeelden gevonden die ik heb gebruikt. 

```js

class App extends React.Component {

  // Constructor 
  constructor(props) {
      super(props);

      this.state = {
          items: [],
 
         DataisLoaded: false
      };
  }

  componentDidMount() {
      fetch(
      "https://api.tvmaze.com/shows/169/episodes")
          .then((res) => res.json())
          .then((json) => {
              this.setState({
                  items: json,
                  DataisLoaded: true
              });
          })
  }
```
Achteraf kwam ik erachter dat het gebruik van class components niet meer erg gebruikelijk is, de code die ik had gevonden was dus redelijk deprecated en zou herschreven moeten worden.

***

**Woensdag 24 november**

Vannochtend hadden we een kort college over hoe je de D3 library kunt gebruiken in React. Daarna hadden we nog een andere talk over de mogelijkheden van 3D animatie in de browser met Three.js (die eigenlijk bedoeld was voor FDND studenten). De talk over Three.js vond ik enorm interessant, en ik denk dat ik me hier nog wel eens in ga verdiepen. Maar voor dit project is het denk ik een stapje te ver. 

```js
export const FetchData = () => {

    const [name, setName] = useState(null);

    useEffect(() => {
        const url = "https://api.tvmaze.com/shows/169/episodes";

        const fetchData = async () => {
            try {
                const response = await fetch(url);
                const json = await response.json();
                console.log(json);
                setName(json[1].name);
            } catch (error) {
                console.log("error", error);
            }
        };

        fetchData();
    }, []);

    return (
        <header className="App-header">
            <h1>{name}</h1>
        </header>       
    );
};

export default FetchData;

```

Ook heb ik het D3 voorbeeld van Angelo werkend gekregen in mijn project. De volgende stap is dus om de lokale data te vervangen met de data die ik uit de API krijg, en aan de hand van die data de chart te tekenen. 

[linkje van de gevonden tutorial](https://designcode.io/react-hooks-handbook-fetch-data-from-an-api)

***

**Donderdag 25 november**

Vandaag had ik een afspraak bij de tandarts, dus ik heb helaas het college over gemist. 

* Nagedacht over wat ik wil toevoegen aan visualisatie (mocht ik die uberhaupt werkend krijgen in react)
* promise verwerkt in fetch functie

***

**Vrijdag 26 november**

* College over error handling en debuggen in react + typescript
* Async Json && fix

***

### Week 2

**Maandag 29 november**

* Tooltip toegevoegd
* colorscale gefixed naar aanleiding van de feedback van Suwi tijdens het vorige vak
* gedeployed op vercel

***

**Dinsdag 30 november**

* filter gefixed (niet op de manier die Angelo aanraadde)
* feedback gegeven en ontvangen van Merlijn

***

**Woensdag 1 december**

* college over performance
* episode details gedeelte toegevoegd als uitbreiding
* routing toegevoegd

***

**Donderdag 2 december**

***

**Vrijdag 3 december**

👀

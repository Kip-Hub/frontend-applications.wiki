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

Vannochtend was er een college over routing in react, maar ik had helaas een afspraak bij de tandarts, dus ik kon er niet bij zijn.

Ik heb vandaag vooral zitten denken over wat ik precies als "toevoeging" aan mijn visualisatie van frontend-data wil maken. Ik zit namelijk met het probleem dat de API die ik gebruik niet veel meer nuttige of relevante informatie heeft dan de ratings van de episodes. Het maken van een extra chart als een pie chart ofzo heeft dus weinig nut. Ik denk dat ik probeer om een detailpagina voor de afleveringen te maken die opent wanneer je op de betreffende bar in de chart klikt.

Verder heb ik mijn fetch functie wéér (voor de laatste keer) aangepast. Ik kan nu de fetchdata functie aanroepen vanuit een component, en de waarde (json) die de fetch returned in een state updaten, om vervolgens de waarde in het component zelf te gebruiken. Echter werkt dit nog niet want de data komt niet op de pagina ondanks dat de fetch werkt.

```js
const FetchData = () => {
    return new Promise(() => {
        d3.json("https://api.tvmaze.com/shows/169/episodes")
        .then((json) => { 
            data = json;
            console.log(data)
        });
        return data
    })
};


const Content = () => {
  const [Json, setJson] = useState(null);
    useEffect(() => {
      FetchData().then(data => setJson(data))
    })

    return (
        <main className="App-content">
        <img src={logo} className="App-logo" alt="logo" />
        { Json[1]?.name } 
      </main> 
    )
}
```

***

**Vrijdag 26 november**

Vannochtend gaf Angelo een college over error handling, debuggen en typescript. Typescript lijkt me wel nuttig om toe te passen, aangezien het me een hoop gedoe kan schelen, maar ik ben bang dat als ik allerlei dingen ga uitproberen in deze 2 weken, het vroeg of laat teveel wordt voor mij om te begrijpen. Dus voor nu skip ik typescript nog even.

Verder vroeg ik Angelo even mee te kijken naar de fetch functie die ik gisteren al heb beschreven, en waarom de data niet getoond wordt. Wat bleek is dat de functie async is, en het component dus wordt gerendered voordat de data is opgehaald. Om dit op te lossen zei Angelo dat ik er enkel `Json &&` voor hoef te zetten. 

```js
const Content = () => {
  const [Json, setJson] = useState(null);

      <div>
        <D3BarChart data={ localApi } />
        {Json && <D3BarChart data={ Json } />}
      </div>

      </main>
```

Tot slot kon ik de data die nu wel werdt geladen, gebruiken om de bar chart van vorig vak mee te tekenen. 

***

### Week 2

**Maandag 29 november**

Vandaag kregen we 's ochtends eerst een kleine uitleg over hoe we onze app kunnen deployen, zodat deze als live versie bekenen kan worden. Hierna heb ik met Vercel meteen mijn app live gezet, aangezien deze automatisch update met commits die ik nog ga maken scheelt me dit tijd aan het eind van de week.

Vervolgens heb ik een tooltip toegevoegd aan mijn bar chart (zoals bij frontend-data)

```js
const mouseOver = () => {   
              d3.select(".tooltip")
              .style("opacity", 1)
            }

            const mouseMove = (d, data) => {
              const x = d.clientX
              const y = d.clientY

              d3.select(".tooltip") // select tooltip element
                .text(data.rating.average) // show the requested data in the element 
                .style("left", x + "px") // assign the position of the  tooltip element to the cursor
                .style("top", y + "px")
            }

            const mouseOut = () => {
              d3.select('.tooltip')
              .style("opacity", 0)
            }
```
Tot slot heb ik de colorscale aangepast die ik gebruik voor de bars in mijn bar chart. Bij frontend-data kreeg ik van Suwi de feedback dat hoe ik de kleuren toen gebruikte eigenlijk niks toevoegd aan de visualisatie, en dat ik zou kunnen proberen om de kleur van de bar afhankelijk te maken van de hoogte van de rating, dat heb ik vandaag gedaan met de volgende code:

```js
//colorscale
 const color = d3.scaleSequential(d3.interpolateRgb("#85d6d6", "#2335cf"))
 color.domain([d3.min(data, (d) => d.rating.average), d3.max(data, (d) => d.rating.average)])

//rect vullen
.attr('fill', (d) => color(d.rating.average));
```

***

**Dinsdag 30 november**

Het is vandaag de bedoeling dat we een feedbacksessie doen met een medestudent. Dit heb ik met Merlijn Bergevoet gedaan. We hebben elkaars repo's bekenen en issues aangemaakt van verbeterpunten die we bij elkaar tegenkwamen.

Ontvangen feedback: [Issues mijn repo](https://github.com/Kip-Hub/frontend-applications/issues)
* Toevoegen van code comments
* Verwijder onnodige/ongebruikte bestanden
* Filter werkend maken 
* Let op leesbaarheid
* Misschien nog react router toevoegen
* Readme uitwerken

Gegeven feedback: [Issues Merlijns repo](https://github.com/mbergevoet/frontend-applications-2021-2022/issues)
* Een linkje werkt niet
* Data fetchen ipv lokale json
* Readme uitwerken
* Tooltip toevoegen
* Wiki updaten
* Code comments toevoegen

Ik had Angelo gevraagd hoe ik mijn filter functie kon uitwerken, want de huidige manier werkte niet. Hij zei dat ik dit of met een context of een state moest doen om data tussen componenten te delen. Hier kwam ik echter niet echt uit, dus ik heb alles in een update functie gezet, die ik vervolgens aanroep bij het filteren (zoals bij het vorige vak ook)

```js
    d3.selectAll("#filter").on("change", (e) => {
      const selectedValue = e.target.value;
      if (selectedValue == "alldata") {
        update(data);
        console.log(selectedValue);
      } else {
        const seasonValue = +selectedValue.split("_")[1];
        const filtered_data = data.filter((d) => d.season === seasonValue);
        update(filtered_data);
        console.log(selectedValue);
      }
    });
  });
```

***

**Woensdag 1 december**

Vannochtend hadden we een college over hoe je de performance van je website kunt monitoren in je browser, iets waar ik me eigenlijk nog nooit in had verdiept. Ik kan me voorstellen dat het erg interessant kan zijn voor grote projecten met klanten etc. maar voor de schaal van dit vak is het niet echt relevant denk ik.

Verder heb ik gewerkt aan de 'toevoeging' aan de bar chart zoals ik die had bij frontend-data. Ik heb een soort tooltip element gemaakt wat details van een episode laat zien als je op de betreffende bar in de chart klikt.

```js
const episodeDetails = (d, data) => {
    const x = d.clientX;
    const y = d.clientY;

    d3.select("#episodeContainer") 
      .classed('hidden', false)
      .style("left", x + "px") 
      .style("top", y + "px");
    d3.select(".episodeImage")
      .attr('src', data.image.medium)
    d3.select(".episodeTitle")
      .text("S" + data.season + "E" + data.number + ": " + data.name)
    d3.select(".episodeAirdate")
      .text(data.airdate)
    d3.select(".episodeSummary")
      .text(removeTags(data.summary))
  }
```

***

**Donderdag 2 december**

Aangezien vandaag om 15:00 de deadline is voor het inleveren, heb ik vandaag mijn tijd besteed aan het maken van mijn documentatie. Vooral het vullen van deze wiki viel me dit vak toch zwaar, en had nog wat aandacht nodig.

***

**Vrijdag 3 december**

👀

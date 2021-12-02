React is een javascript framework wat gebruikt wordt om met het idee om grote projecten beheersbaar te maken door delen van een app op te splitsen in componenten. 

## Components

Components zijn als het ware de bouwstenen van een app in React. Het idee is dat een component bestaat uit een functie of class die een input nodig heeft om vervolgens elementen in de DOM te laten renderen.

```js
const Header = () => {

    return (
      <header>
        <h1>Heading</h1>
      </header>
    )
}

export default Header
```

## Hooks

Een hook is een manier voor een functional component om te 'hooken' in de React lifecycle en state. Hooks maken het makkelijk om logica te hergebruiken in verschillende componenten. 

### useState

Met useState kun je  de state van een variabele als het ware opslaan. Hieronder in het voorbeeld is stateVariable de state van de variabele, en setStateVariable wordt gebruikt om die state te wijzigen.

```js
const [ stateVariable, setStateVariable ] = useState(null);
```

### useEffect

useEffect is eigenlijk hetzelfde als componentDidMount. Het voert iets uit wanneer het component waarin het staat, is gerendered.

```js
useEffect(() => {
  console.log('mount');
}, []);
```

### useContext

Context is handig om data door te geven in je app te zonder dat je steeds proper mee moet geven aan components.

```js
const NumberContext = React.createContext();

function App() {
  // Use the Provider to make a value available to all
  // children and grandchildren
  return (
    <NumberContext.Provider value={42}>
      <div>
        <Display />
      </div>
    </NumberContext.Provider>
  );
}
```

### Sources

https://medium.com/the-andela-way/understanding-react-components-37f841c1f3bb  
https://serverless-stack.com/chapters/understanding-react-hooks.html  
https://daveceddia.com/usecontext-hook/
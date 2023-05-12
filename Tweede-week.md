## Week 2

Nadat ik vorige week goed na heb kunnen denken over wat ik wilde gaan maken. Ben ik als eerste bezig gegaan met de basis die ik voor de meeste projecten deze minor op heb gezet, een simpele express server met een socket.io connectie. Hierbij heb ik voor nu 1 event die de spelers aanmaakt en hun movement update maar de code daarvoor leg verder op de pagina uit. 

Hieronder dus eerst de code voor mijn server:

```js
import express from 'express';
import http from 'http';
import { Server } from 'socket.io';
import routes from "./routes/routes.js";
import playerMovement from "./events/playerMovement.js";

const app = express();
const server = http.createServer(app);
const io = new Server(server);
const port = process.env.PORT || 4200;

app.use(express.static("./public"));
app.set('view engine', 'ejs');
app.use(routes)

io.on('connection', (socket, players, nextPlayerIndex) => {
 playerMovement(socket, io, players, nextPlayerIndex);
});

server.listen(port, () => console.info(`App listening on port ${port}`));
```

De code is redelijk straight forward en maakt gebruikt van een mappenstructuur met een routes en controllers. Ook gebruik ik EJS als templating engine, en gebruik ik een `public` map voor alle static assets. Mijn bestandstructuur ziet er als volgend uit.

```bash
├── app.js
├── views
│   ├── pages
│   │   ├── index.ejs
│   ├── partials
│   │   ├── head.ejs
├── events
│   ├── **/*.js
├── public
│   ├── css
│   │   ├── **/*.css
│   ├── js
│   │   ├── client.js
│   │   ├── modules
│   │   │   ├── **/*.js
│   ├── fonts
├── node_modules
├── README.md
├── LICENSE
├── package.json
├── package-lock.json 
└── .gitignore
```

Hierna heb ik mij bezig gehouden met het opzetten van een html canvas om hier met JavaScript een paar blokjes in te genereren. De code hieronder zorgt ervoor dat er een rood blokje op het canvas neer word gezet op coördinaat x: 0 en y: 0 en voor een tweede speler een blauw blokje met dezelfde coördinaten. 

```js
const socket = io();
const canvas = document.querySelector('canvas');
const playerColors = ['red', 'blue', 'green', 'yellow'];
const ctx = canvas.getContext('2d');
``` 

Met dit stukje initialiseer ik de basis dingen, een socket connectie, kleuren van de 4 spelers en een canvas waar alles in moet komen met de context van de canvas die in mijn geval 2d is.


```js
let playerIndex;
let players = {};

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;
```

Daarna zet ik een playerIndex globale `playerIndex` op, dit variabel gebruik ik om in andere functies aan te geven welke speler we het over hebben, rood is dus 1 en blauw is 2. Ook is er een `players` variabel die word gevuld met spelers door de server met een `allPlayers` socket event op de server.

``` js
function drawPlayers(players) {
 for (const id in players) {
  if (players.hasOwnProperty(id)) {
  const player = players[id];
  const color = id === socket.id ? 'red' : 'blue';
  ctx.fillStyle = color;
  ctx.fillRect(player.x, player.y, 20, 20);
  }
 }
}
```

De `drawplayers` functie zorgt ervoor dat de spelers op het canvas worden getekend. Dit gebeurt door een for loop die door de `players` variabel heen loopt en voor elke speler een blokje tekent op de coördinaten die de speler op dat moment heeft.

```js
function redrawCanvas() {
 ctx.clearRect(0, 0, canvas.width, canvas.height);
 drawPlayers(players);
 requestAnimationFrame(redrawCanvas);
}

requestAnimationFrame(redrawCanvas);
```

De `redrawcanvas` functie is er om te zorgen dat bij elk frame het canvas te refreshen, en de blokjes opnieuw te tekenen. Hierbij is `ctx` het variabel voor de canvas context, en zorgt `clearRect` ervoor dat de blokjes worden verwijderd. Daarna word de drawplayers functie weer aangeroepen met aanpaste `players` data. Aan het einde heb je nog de `requestAnimationFrame` die ervoor zorgt dat de functie zichzelf blijft aanroepen zodat je een smooth animation idee krijgt.

```js
document.addEventListener('keydown', (event) => {
let x = 0;
let y = 0;

if (event.key === 'ArrowUp') {
 console.log('up')
 y = -10;
} else if (event.key === 'ArrowDown') {
 console.log('down')
 y = 10;
} else if (event.key === 'ArrowLeft') {
 console.log('left')
 x = -10;
} else if (event.key === 'ArrowRight') {
 console.log('right')
 x = 10;
}
socket.emit('playerMoved', { x, y });
});
```

Bij het volgende stukje word er geluistert naar welke pijltoets er word ingedrukt, en op basis daarvan beweegt het blokje in de juiste richting 10 pixels die kant op. Daarna word de `playerMoved` naar de server geëmit om de positie te updaten. 

```js
socket.on('playerIndex', (index) => {
 playerIndex = index;
});

socket.on('playerMoved', ({ id, x, y }) => {
 players[id].x += x;
 players[id].y += y;
});

socket.on('allPlayers', (allPlayers) => {
 console.log('allPlayers', allPlayers);
 players = allPlayers;
});

socket.on('newPlayer', (id) => {
 players[id] = { x: 0, y: 0 };
});

socket.on('playerDisconnected', (id) => {
 delete players[id];
});
```

Dit zijn uiteindelijk de sockets die aan het einde van deze week heb geschreven. 

- De `playerMoved` socket luistert naar de `playerMoved` socket event die de server verstuurd. Hierbij word de positie van de speler aangepast met de x en y waardes die de server meegeeft. 
- De `allPlayers` socket luistert naar de `allPlayers` socket event die de server verstuurd. Hierbij word de `players` variabel aangepast naar de data die de server meegeeft. 
- De `newPlayer` socket luistert naar de `newPlayer` socket event die de server verstuurd. Hierbij word er een nieuwe speler toegevoegd aan het `players` variabel en zet de x en y op 0. 
- En als laatste de `playerDisconnected` socket luistert naar de `playerDisconnected` socket event die de server verstuurd. Hierbij word de speler verwijderd uit het `players` variabel als de speler disconnect.
- Deze socket luistert naar een `playerIndex` event die de server verstuurd. Hierbij word het `playerIndex` variabel aangepast naar de index die de server meegeeft.


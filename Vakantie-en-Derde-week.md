## De vakantie

Ik merkte in de vakantie wel dat ik niet heel veel vertrouwen meer had in mijn project en of het allemaal wel ging lukken. De vrijdag voor de vakantie kwam ik tot de constatering dat er nog wat bugs in mijn project zaten, waar ik niet van wist hoe ik ze op moest lossen. De grootste was dat bij een disconnect of internet dat wegvalt hij de coordinaten niet opslaat waardoor de twee spelers out of sync raken. Omdat ik een gauntlet game wilde maken moest er nog heel wat gebeuren om de game af te maken, hierom heb ik toch besloten om mijn concept iets te veranderen. Ik wilde toch gaan naar een chat zoals de meeste mensen gingen maken. Daarom heb ik toch nog een chat geïmplementeerd, deze kan je met de enter knop openen en sluiten. 

## De derde week

Aan het begin van de laatste week ben ik toch nog even naar Justus toe gegaan om te vragen hoe verder. Hij heeft mij uiteindelijk nog geholpen met het kijken naar een manier om de x en y coördinaten van gebruikers op te kunnen slaan. Na een tijdje kijken kwam ook hij tot de constatering dat het vrij lastig is, omdat een socket.id bij elke sessie uniek is. Het is dus moeilijk om daar een waarde aan te koppelen. Hij heeft toen nog even gekeken of er een ander soort id is in socket.io die specifieker is. Maar die kon hij helaas niet vinden en gaf mij het advies dat als ik het toch nog zou willen doen dat ik het op zou moeten lossen met middleware. Maar dit was allemaal redelijk kortdag en daarom heb ik me maar gefocused op het maken van een disconnect/reconnect popup.

## Refactoring

Ik heb deze week ook mijn code nog opgeschoond en wat stukjes verplaatst naar modules. Een van de meest belangrijke dingen die ik heb gedaan is het weghalen van de limieten van spelers. Deze stonden nog van de vorige week op 4, rood, blauw, geel, groen. Maar omdat er dus ook meerdere mensen in een kunnen komen moest ik kiezen, meerdere rooms of oneindige spelers. Meerdere rooms leek mij ingewikkeld met een canvas daarom heb ik een functie geschreven om random kleuren te genereren en deze aan spelers te koppelen.

```js
// getRandomColor module
function getRandomColor() {
  const letters = '0123456789ABCDEF';
  let color = '#';
  for (let i = 0; i < 6; i++) {
    color += letters[Math.floor(Math.random() * 16)];
  }
  return color;
}

export default getRandomColor;
```

```js
import getRandomColor from "./getRandomColor.js"

function initPlayers(socket, io) {
  const color = getRandomColor();
  console.log(`User ${color} with id: ${socket.id} connected`);

  players[socket.id] = { 
    x: 0,
    y: 0, 
    color 
  };

  socket.emit('allPlayers', players);
  socket.broadcast.emit('newPlayer', socket.id);
  io.emit('playerColor', color, socket.id);

  socket.on('playerMoved', ({ x, y }) => {
    players[socket.id].x = x;
    players[socket.id].y = y;
    socket.broadcast.emit('playerMoved', { id: socket.id, x, y });
    socket.emit('playerMoved', { id: socket.id, x, y });
  });

  socket.on('disconnect', () => {
    console.log(`User ${color} disconnected`);
    socket.broadcast.emit('playerDisconnected', socket.id);
    delete players[socket.id];
  });
}
```

Hierbij heb ik dus de `playerMovement` functie herschreven naar de `initPlayers` functie. In deze functie word er een random kleur gepakt en in het color variabel gestopt. Deze kleur kan ik nu weer doorgeven aan de `playerColor` socket. Hierbij wilde ik ook zo veel mogelijk van de globale variabelen af. Omdat ik nu niet meer een maximaal aantal spelers heb, heb ik dus de `playerIndex` het raam uit kunnen gooien.

```js
canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

window.addEventListener('resize', () => {
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
});
```

Ik heb ook mijn canvas resize stukje naar zijn eigen module veranderd, en een stukje toegevoegd waardoor er ook word geluisterd bij een resize van het scherm. Want dit werd alleen eerst gedaan bij het laden van de pagina. 

```js
socket.on('playerColor', (color, socketId) => {
  players[socketId].color = color;
});

socket.on('connect', () => {
  const reconnectMessage = document.querySelector('body > p');
  if (reconnectMessage) {
    reconnectMessage.style.display = 'none';
  }
});

socket.io.on("reconnect_attempt", () => {
  const reconnectMessage = document.querySelector('body > p');
  reconnectMessage.style.display = 'block';
  reconnectMessage.textContent = 'Attempting to reconnect...';
});
```

- Ik heb ook een paar nieuwe sockets toegevoegd aan mijn website. De `playerColor` word van de server naar de client gestuurd met twee parameters die worden verzonden door de server, een `color` en `socketId`. Daarna word de kleur van de player veranderd doormiddel van de `players[socketId].color = color;`. 
- Hierbij ook nog een connect socket die checkt of er iets in het `reconnectMessage` element staat, zo ja dan word deze op `display:none` gezet.
- Hierna heb je de reconnect socket die een bericht laat zien als de client aan het reconnecten is.





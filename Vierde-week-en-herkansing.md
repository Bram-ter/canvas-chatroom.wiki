## Week 4 / Herkansing

In de laatste vierde week heb ik mij gericht op het werkend krijgen/uitbreiden van mijn chat. Hiervoor had ik de afgelopen week het volgende op mijn lijstje staan.

- De chatnaam van de speler moet ook boven de speler in de canvas komen te staan.
- De berichten uit de chat moeten ook in een soort chatbubble boven de speler komen te staan.
- In de chat moet de speler zijn naam weer aan moeten passen, en moet dit ook worden vervangen in de canvas.
- Fix het refresh probleem dat ik eerst had bij het verzenden van een bericht.

### Chatnaam boven de speler

Het eerste wat ik wilde tackelen was dat ik ervoor wilde zorgen dat de naam die de persoon in heeft gevuld bij het laden van de pagina niet alleen in de chat zou staan maar ook boven het blokje van de speler. Hiervoor heb ik mijn players object uitgebreid met een `name` variabel. Deze is eerst leeg maar word later aangevuld door de naam die de speler opgeeft.

```js
players[socket.id] = { 
 x: 0,
 y: 0, 
 color,
 name: ''
};
```

Ik heb de `playerColor` emit iets aangepast en ervoor gezorgd dat ook de speler zijn naam mee word gestuurd zodat niet alleen de kleur, maar ook de naam mee word gestuurd.

Verder heb ik ook een nieuwe socket aangemaakt genaamd `updateName` en deze luistert naar de wat er word ingevuld in de alert op de client side. De naam word opgeslagen in een variabel genaamd `newName` en word geëmit naar de server. Op de server word de naam aangepast in het players object en doorgestuurd naar de client met de `playerNameUpdated` socket.

```js
// Server side
io.emit('playerColor', color, socket.id, players[socket.id].name);

socket.on('updateName', (name) => {
  const playerId = socket.id;
  players[playerId].name = name;
  io.emit('playerNameUpdated', { playerId, name });
});

// Client side
function showAlert() {
  const newName = prompt('Please enter your name:');
  if (newName) {
    invisibleSpan.textContent = newName;
    localStorage.setItem('username', newName);
    socket.emit('updateName', newName);
  }
}
```

Met de volgende socket word er geluisterd naar de `playerNameUpdated` event die door de server mee word gestuurd. Hierbij word de `name` en `playerId` van de speler aangepast naar die in het players object op de server.

```js
socket.on('playerNameUpdated', ({ playerId, name }) => {
  players[playerId].name = name;
});
```





### Chatbubble boven de speler


### Aanpasbare chatnaam


### Refresh probleem fix


## Week 4 / Herkansing

In de laatste vierde week heb ik mij gericht op het werkend krijgen/uitbreiden van mijn chat. Hiervoor had ik de afgelopen week het volgende op mijn lijstje staan.

- De chatnaam van de speler moet boven de speler in de canvas komen te staan.
- De berichten uit de chat moeten in een soort chatbubble boven de speler komen te staan.
- Een werkende chat waar berichten worden weergegeven, en wie het heeft gezegd (blokje en naam).
- Een chat history toevoegen die ook meescrolt met nieuwe berichten.
- In de chat moet de speler zijn naam weer aan kunnen passen, de naam moet ook aangepast worden in de canvas.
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

Ik heb de `playerColor` emit iets aangepast en ervoor gezorgd dat ook de speler zijn naam mee word gestuurd zodat niet alleen de kleur, maar ook een naam boven het blokje verschijnt.

Verder heb ik ook een nieuwe socket aangemaakt genaamd `updateName` en deze luistert naar de wat er word ingevuld in de alert op de client side. De naam word opgeslagen in een variabel genaamd `newName` en word geëmit naar de server. De functie checkt dan met een if statement of value van `newName` niet leeg is, en zet hij de naam naar de localStorage, verstopt hij de modal weer en op de server word de naam aangepast in het players object en doorgestuurd naar de client met de `playerNameUpdated` socket.

```js
// Server side
io.emit('playerColor', color, socket.id, players[socket.id].name);

socket.on('updateName', (name) => {
  const playerId = socket.id;
  players[playerId].name = name;
  io.emit('playerNameUpdated', { playerId, name });
});

// Client side
function submitName() {
  const nameInput = document.getElementById("nameInput");
  const newName = nameInput.value.trim();

  if (newName !== '') {
    invisibleSpan.textContent = newName;
    localStorage.setItem('username', newName);
    socket.emit('updateName', newName);
    chatShortcut.classList.add('show');
    hideModal();
    nameSubmitted = true;
  } else {
    alert('Name cannot be blank. Please try again.');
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

Het leek mij ook leuk om ervoor te zorgen dat de berichten die gebruikers naar elkaar zouden sturen ook in een chatbubble op het canvas zouden verschijnen, leuk voor als iemand de chat een keer niet open heeft.

Ik ben begonnen met het maken van een submit event van het formulier. Deze heeft `e.preventDefault();` om ervoor te zorgen dat het herlaad probleem dat ik eerst had niet meer voorkomt. Hierna maak ik twee variabelen aan, het `message` variabele aan de value van het `messageInput` op en haalt alle witruimtes weg. Ik heb ook een `username` variabel aangemaakt die de textContent van het `invisibleSpan` element pakt. Dit is de naam die de gebruiker heeft ingevuld bij het laden van de pagina.

Hierna word er gekeken of het bericht niet leeg is, zo ja dan word de `username` opgeslagen in de localStorage en word er een `chatMessage` en `bubbleMessage` geëmit naar de server. De `chatMessage` word gebruikt om de berichten in de chat te zetten, en de `bubbleMessage` word gebruikt om de berichten in de canvas chatbubble te zetten.

En als laatste word de value van het `messageInput` leeg gemaakt zodat de gebruiker weer een nieuw bericht kan typen.

```js
const chat = document.querySelector('form');
const messageInput = document.getElementById('message');
const invisibleSpan = document.getElementById('username');

chat.addEventListener('submit', (e) => {
  e.preventDefault();
  const message = messageInput.value.trim();
  const username = invisibleSpan.textContent;

  if (message !== '') {
    localStorage.setItem('username', username);

    socket.emit('chatMessage', { username, message });
    socket.emit('bubbleMessage', { message });

    messageInput.value = '';
  }
});
```

Dit is dan het stukje op de server dat communiceert met het stukje op de client. Het eerste variabel `playerId` identificeert de speler zijn `socket.id`. Ook heb ik een `playerName` variabel die de naam van de speler pakt uit het players object. En daarna is er ook nog een `message` variabel die de `msg.message` pakt uit de `bubbleMessage` socket. Hierna word er een `bubbleMessage` socket geëmit naar de client met de al de values van deze variabelen.

```js
socket.on('bubbleMessage', (msg) => {
    const playerId = socket.id;
    const playerName = players[playerId].name;
    const message = `${msg.message}`;
  
    io.emit('bubbleMessage', { senderId: playerId, username: playerName, message });
  });
```

In het stukje client side maak ik eerst een variabel die de tijd dat de bubble gezien moet worden weergeeft. Daarna wordt de code `senderId` toegewezen aan de `msg.senderId` dat het ID is van degene die een bericht heeft gestuurd. Hierna check ik met een if statement of de `senderId` overeenkomt met de `socket.id` van de player in het `players` object. Als deze overeenkomen, dan wordt het bericht `msg.message` toegewezen aan de `message` variabel van de speler in het `players` object. En als laatste maak ik met een `setTimeout` de `message` variabel weer leeg nadat de tijd van het `bubbleDuration` variabel is verstreken.

```js
socket.on('bubbleMessage', (msg) => {
  const bubbleDuration = 5000;
  const senderId = msg.senderId;
  if (players[senderId]) {
    players[senderId].message = msg.message;

    setTimeout(() => {
      players[senderId].message = null;
    }, bubbleDuration);
  }
});
```

### Een werkende chat

Hetgene wat bij de oplevering niet heel lekker ging was mijn chat. Daarom heb ik deze week veel tijd gestoken in het werkend krijgen van de chat. Hierbij liep ik tegen een probleempje aan dat ik mijn chat berichten en bubble berichten door elkaar haalde waardoor hij twee berichten uit zou spugen in de chat, op de volgende manier:

```
Bram: Bram: hallo
Bram: hallo
```

Daarom heb ik de twee berichten opgedeeld in twee verschillende sockets, de `chatMessage` and de `bubbleMessage`. Omdat ze redelijk hetzelde doen lijken ze ook een beetje op elkaar. De `chatMessage` socket doet hetzelfde als die van de bubbleMessage alleen emit hij minder data mee terug naar de gebruiker.  

```js
socket.on('chatMessage', (msg) => {
    const playerId = socket.id;
    const playerName = players[playerId].name;
    const message = `${playerName}: ${msg.message}`;
  
    io.emit('chatMessage', { username: playerName, message });
  });
```

Dan nu de socket in the client side. De volgende socket zorgt ervoor dat de berichten die worden verstuurd door de gebruikers in de chat terecht komen. De eerste twee variabelen spreken redelijk voorzich, de eerste maakt een `li` aan en de tweede is de container voor de berichten. Met de regel daarna geef ik aan dat een `li` zijn textContent gelijk is aan de `msg.message` die de server meegeeft, en dat hij hem daarna moet toevoegen aan de `messageHistory` container. Ook kijk ik nog of het bericht dat gestuurd is van jouw is, zo ja dan komt er een class op waardoor hij er anders uitziet. En als allerlaatste roep ik de `autoScroll` functie aan die ervoor zorgt dat de chat automatisch naar beneden scrollt als er een nieuw bericht is.

```js 
socket.on('chatMessage', (msg) => {
  const messageElement = document.createElement('li');
  const messageHistory = document.getElementById('messageHistory');

  messageElement.textContent = `${msg.message}`;

  const beforeElement = document.createElement('span');
  beforeElement.classList.add('message-before');
  beforeElement.style.backgroundColor = msg.color;

  messageElement.prepend(beforeElement);
  messageHistory.appendChild(messageElement);

  if (msg.username === invisibleSpan.textContent) {
    messageElement.classList.add('my-message');
  }

  autoScroll();
});

function autoScroll() {
  const messageHistory = document.getElementById('messageHistory');
  messageHistory.scrollTop = messageHistory.scrollHeight;
}
```

### Chat history

Wat mij ook leuk leek was om te kijken of ik ervoor kon zorgen dat nieuwe spelers ook zouden kunnen kijken wat er gezegd is in de chat. En dan ook denkend aan wie en welke kleur zij waren.

De socket is eigenlijk hetzelfde als degene in het werkende chat voorbeeld van hierboven, alleen heb ik hier functionalieit aantoe gevoegd zodat de naam, kleur en het bericht van de speler toegevoegd worden aan de array bij een bericht. Daarna ook een kleine if statement die ervoor zorgt dat de array niet groter word dan 50 berichten.

```js
let chatHistory = [];

socket.on('chatMessage', (msg) => {
    const playerId = socket.id;
    const playerName = players[playerId].name;
    const message = `${playerName}: ${msg.message}`;

    chatHistory.push({ username: playerName, color: players[playerId].color, message });

    if (chatHistory.length > 50) {
      chatHistory.shift();
    }
  
    io.emit('chatMessage', { username: playerName, color: players[playerId].color, message });
  });
```

De volgende socket zorgt ervoor dat de chat history word opgehaald en verstuurd naar de client. Hierbij word de `chatHistory` array meegegeven aan de client als hij connect.

```js
// Server side
socket.on('getChatHistory', () => {
    socket.emit('chat history', chatHistory);
  });

// Client side
socket.on('connect', () => {
  const reconnectMessage = document.querySelector('body > p');
  if (reconnectMessage) {
    reconnectMessage.style.display = 'none';
  }

  socket.emit('getChatHistory');
});
```

Het volgende stukje is een volledig nieuwe socket en zorgt ervoor dat de data uit de `chatHistory` word toegevoegd aan het element met de id `messageHistory` wat in dit geval de chat is dus. Hierbij maak ik een for loop die over alle elementen in de `chatHistory` array heen looped en voor elk bericht een `li` element aanmaakt. Daarna word er een `span` element aangemaakt die de kleur van de speler zijn blokje heeft. Deze word toegevoegd aan het `li` element en deze heb ik met CSS zo gepositioneerd dat het op een soort profielfoto lijkt. Daarna word de `textContent` van het `li` element gelijk aan het bericht dat de speler heeft gestuurd. Als laatste kijk ik ook nog of het bericht dat gestuurd is van jouw is, zo ja dan komt er een class op waardoor hij er anders uitziet dan andere berichten.

```js
socket.on('chat history', storedChatHistory => {
  chatHistory = storedChatHistory;

  const messageHistory = document.getElementById('messageHistory');
  messageHistory.innerHTML = '';

  for (const msg of chatHistory) {
    const messageElement = document.createElement('li');
    messageElement.textContent = `${msg.message}`;

    const beforeElement = document.createElement('span');
    beforeElement.classList.add('message-before');
    beforeElement.style.backgroundColor = msg.color;

    messageElement.prepend(beforeElement);

    if (msg.username === invisibleSpan.textContent) {
      messageElement.classList.add('my-message');
    }

    messageHistory.appendChild(messageElement);
  }
});
```

### Aanpasbare chatnaam

Deze is niet heel spannend, maar wel belangrijk. Doormiddel van een button in UI heb ik ervoor gezorgt dat de gebruiker bij het openen van de chat zijn naam kan veranderen. De alert word dan opnieuw geopent, en omdat het dezelfde functie is als je gebruikt voor het maken van je naam word het hele riedeltje van hierboven opnieuw uitgevoerd en dus word ook je naam in de canvas opnieuw gezet.

```js
changeNameButton.addEventListener('click', showModal);
```

### Refresh probleem fix

Deze is ook niet heel uitgebreid maar wel belangrijk. In mijn vorige heb ik de chat toggleable gemaakt met de enter key, omdat dit normaal ook een knop is om je bericht te verzende gingen er veel dingen kapot. Ook had ik een functie die de chat/canvas zou refreshen bij elk toegevoegd bericht daardoor gingen er veel dingen kapot. Daarom heb ik ervoor gekozen om dat deel eruit te slopen en de chat met de Z knop aan te zetten, en doormiddel van een kruisje rechtsboven weer uit te zetten. Ook word bij het openen van de chat de tooltip voor de shortcut verborgen.

```js
const chatWindow = document.querySelector('body main section');
const closeButton = document.getElementById('close-button');
const chatShortcut = document.querySelector('footer');

document.addEventListener('keyup', (e) => {
  if ((e.key === 'z' || e.key === 'Z') && nameSubmitted) {
    chatWindow.classList.add('show');
    chatShortcut.classList.add('hidden');
  }
});

closeButton.addEventListener('click', () => {
  chatWindow.classList.remove('show');
});
```


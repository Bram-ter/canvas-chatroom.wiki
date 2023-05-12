## Project opzet

Ik ben als eerste bezig gegaan met de basis die ik voor elk project op heb gezet deze minor, een simpele express server met een socker.io connectie. Hierbij heb ik voor nu 1 event die de spelers aanmaakt en hun movement update maar de code daarvoor leg ik zo uit. Hieronder dus eerst de code voor mijn server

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

Hierna heb ik mij bezig gehouden met het opzetten van een html canvas om hier met JavaScript een paar blokjes in te genereren. 




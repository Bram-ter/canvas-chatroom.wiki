## Project opzet

Ik ben als eerste bezig gegaan met de basis die ik voor elk project op heb gezet deze minor, een simpele express server. 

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

Hierna heb ik mij bezig gehouden met het opzetten van een html canvas om hier met JavaScript een paar blokjes in te genereren. 


# Server.js Defense Notes

## What the server does

`server.js`:

- starts the local Node.js server;
- sends the website files to the browser;
- communicates with the browser through Socket.IO;
- creates and stores the game;
- places the ships;
- checks attacks and turns;
- controls the AI bot;
- sends safe board data back to the browser.

The server is the source of truth. The browser displays the game, but the
server decides whether a move is valid and what happens next.

## Imports and constants

### Imports

- `express` serves HTML, CSS, JavaScript, and images.
- `http` creates the HTTP server.
- `path` safely creates file paths.
- `Server` from `socket.io` provides real-time browser-server communication.

### Constants

- `PORT = 3000` is the local server port.
- `BOARD_SIZE = 10` creates a 10 by 10 board.
- `FLEET = [5, 4, 3, 3, 2]` contains the length of every ship.
- `WATER`, `SHIP`, `HIT`, and `MISS` are symbols sent to the frontend.

## Server setup

### `express()`

Creates the Express application.

### `http.createServer(app)`

Creates an HTTP server that uses the Express application.

### `new Server(server)`

Connects Socket.IO to the same HTTP server.

### `games = new Map()`

Lets the server find a game using a browser's socket ID.

- key: the unique `socket.id`;
- value: the game object;
- in AI mode, one socket has its own game;
- in multiplayer, both socket IDs point to the same shared game.

### `app.use(express.static(__dirname))`

Allows Express to serve static project files such as HTML, CSS, JS, and images.

### `app.get("/")`

Handles a request to `/` and sends `index.html`.

`__dirname` is the folder containing `server.js`. `path.join()` creates the
correct full path on the operating system.

### `server.listen(PORT)`

Starts the server on `http://localhost:3000`.

## Socket.IO events

### `io.on("connection")`

Runs whenever a browser connects. The `socket` object represents that one
browser connection.

### `joinGame`

Reads the selected mode. It calls `joinMultiplayerGame()` for multiplayer or
`startAiGame()` for Human vs AI.

### `attack`

Receives `{ rowIndex, colIndex }` and sends it to the correct AI or multiplayer
attack function.

### `restartGame`

Restarts the current AI game or the shared multiplayer game.

### `disconnect`

Calls `leaveGame()` to remove the socket and handle a multiplayer opponent.

## Game and board creation

### `createAiGame()`

Creates the full game object:

- `playerBoard`: the human board;
- `botBoard`: the AI board;
- `botTargets`: nearby cells remembered after a bot hit;
- `currentTurn`: `"human"` or `"bot"`;
- `gameOver`: whether the game has ended;
- `winner`: `"Human"`, `"AI Bot"`, or `null`.

### `startAiGame(socket)`

Leaves an old game, creates an AI game, stores it using `socket.id`, and sends
the first status and game-state events.

### `createBoardWithFleet()`

Creates an empty board, places the fleet on it, and returns the finished board.

### `createBoard()`

Creates a 10 by 10 two-dimensional array. Every cell contains:

```js
{
  hasShip: false,
  wasShot: false,
  shipId: null
}
```

`shipId` identifies which cells belong to the same ship.

## Ship placement

### `placeFleet(board)`

Loops through `FLEET` and tries to place every ship.

- `shipLength` is the current ship's length.
- `shipIndex` is its position in `FLEET`.
- `shipId = shipIndex + 1`, so ship IDs are `1` to `5`.
- orientation and starting position are selected randomly.
- the `while` loop retries until the position is valid.

The ID is not random. It is based on the ship's order in `FLEET`. Therefore,
the two 3-cell ships still have different IDs.

### `canPlaceShip(...)`

Checks every planned cell before placing a ship.

For a horizontal ship, the column changes:

```js
row = rowIndex;
col = colIndex + offset;
```

For a vertical ship, the row changes:

```js
row = rowIndex + offset;
col = colIndex;
```

It returns `false` if a cell is outside the board or touches another ship.

### `hasNeighboringShip(...)`

Checks the selected cell and all eight surrounding cells. This prevents ships
from touching horizontally, vertically, or diagonally.

### `placeShip(...)`

Writes the ship into the board after validation:

- sets `hasShip` to `true`;
- assigns the same `shipId` to all cells of that ship.

## Human attack logic

### `handleAiPlayerAttack(...)`

Controls a human attack in this order:

1. Reject the attack if the game is over.
2. Reject it if it is not the human's turn.
3. Reject coordinates outside the board.
4. Reject a cell that was already attacked.
5. Mark the selected cell as shot.
6. If it is a hit, check whether the ship or fleet was destroyed.
7. After a hit, the human shoots again.
8. After a miss, the bot starts its turn.

The server performs these checks so the browser cannot decide game results by
itself.

## AI bot logic

### `makeBotTurn(game)`

Keeps making bot moves while:

- the game is not over; and
- it is still the bot's turn.

The bot shoots again after a hit. Its turn ends after a miss.

### `makeBotMove(game)`

Chooses one valid cell, marks it as shot, and returns the result. After a hit,
it saves nearby cells as priority targets.

### `getAvailableCells(board)`

Collects every cell that has not been shot. This prevents repeated bot shots.

### `getBotMove(game, availableCells)`

First removes invalid saved targets.

- If `botTargets` contains cells, the bot uses the first one.
- Otherwise, it chooses a random available cell.

### `addBotTargets(...)`

After a hit, saves the four direct neighbors:

- above;
- below;
- left;
- right.

It does not add diagonal, outside, already-shot, or duplicate cells.

### `isValidBotTarget(...)`

Returns `true` only when a target is inside the board and has not been shot.

## Sending data to the browser

### `sendAiGameState(socket, game)`

Sends the current boards, turn, winner, and game status through the
`gameState` Socket.IO event.

The human's board shows ships. The opponent's board hides unhit ships.

### `sendAiGameUpdate(...)`

Sends a message, sends the new game state, and optionally emits `gameOver`.

If it receives an array of messages, `join(" ")` combines them into one string.

### `boardToDisplayRows(board, showShips)`

Converts internal cell objects into display symbols:

- hit ship: `X`;
- missed shot: `o`;
- visible unhit ship: `S`;
- everything else: `.`.

`showShips` is `false` for the opponent board, so the player cannot see the
bot's unhit ships.

## End-game and ship checks

### `finishGame(game, winner)`

Sets `gameOver` to `true` and saves the winner.

### `areAllShipsSunk(board)`

Returns `true` when every ship cell was shot.

The condition `!cell.hasShip || cell.wasShot` means:

- water cells are acceptable; or
- a ship cell must already be shot.

### `getDestroyedShipMessage(...)`

Finds all cells with one `shipId`. If all of them were shot, it creates a
message saying that the whole ship was destroyed.

### `getShipCells(board, shipId)`

Collects all cells that belong to one ship.

## Small helper functions

### `isBoardCell(rowIndex, colIndex)`

Checks that row and column indexes are between `0` and `9`.

### `getCellName(rowIndex, colIndex)`

Converts array indexes into game coordinates:

```js
return `${String.fromCharCode(65 + rowIndex)}${colIndex + 1}`;
```

- character code `65` is `A`;
- rows `0-9` become letters `A-J`;
- columns `0-9` become numbers `1-10`.

Example: row `2`, column `4` becomes `C5`.

### `getRandomIndex(max)`

Returns a random whole number from `0` to `max - 1`.

`Math.random()` creates a decimal below `1`, and `Math.floor()` removes the
decimal part.

## Complete game flow

1. Node.js starts `server.js`.
2. Express sends the website to the browser.
3. Socket.IO connects the browser to the server.
4. The browser emits `joinGame`.
5. The server creates two boards and places ships.
6. The server emits `gameState`.
7. The player clicks the opponent board and emits `attack`.
8. The server validates the attack and updates the game.
9. After a miss, the AI bot makes its moves.
10. The server sends the updated state back to the browser.
11. The browser rerenders both WebDataRocks tables.

## Short defense explanation

> My Node.js server controls the complete game state. Express serves the
> project files, and Socket.IO exchanges events between the browser and server.
> Each browser gets a game stored by its socket ID. The server creates two
> 10-by-10 boards, places non-touching ships, validates attacks, controls turns
> and the AI bot, checks destroyed ships and the winner, and sends display-safe
> board arrays to the frontend.

## Two-player mode

The project supports two modes:

- `ai`: one human plays against the server bot;
- `multiplayer`: two browser tabs play against each other.

The selected mode is passed in the URL and sent with `joinGame`.

### `waitingSocketId`

Stores the socket ID of the first multiplayer player. When another player
joins, the server pairs them and clears this value.

### `createMultiplayerGame(socketId)`

Creates one shared game with two boards, two player positions, Player 1's turn,
and a unique Socket.IO room name.

### `joinMultiplayerGame(socket)`

- The first player becomes Player 1 and waits.
- The second player becomes Player 2.
- Both sockets reference the same game object and join the same room.

### `handleMultiplayerAttack(...)`

Checks the player, turn, coordinates, and selected opponent cell. A hit keeps
the same turn, while a miss gives the turn to the other player.

### `sendMultiplayerGameState(...)`

Creates a separate view for each player. Each player receives their own visible
ships and an opponent board with hidden unhit ships.

### `sendMultiplayerUpdate(...)`

Sends the message and updated game state to both connected players.

### `restartMultiplayerGame(game)`

Creates two new boards and returns the first turn to Player 1.

### Multiplayer disconnect

If one tab closes, the shared match ends. The connected player is placed back
into the waiting position for a new opponent.

### Short multiplayer explanation

> Socket.IO gives every tab a unique socket ID. The server saves the first
> multiplayer socket as waiting and pairs it with the next socket. Both socket
> IDs point to one shared game, but the server sends each player a different
> board view. Every attack is validated on the server and then both tabs
> receive the updated state.

# Battle.js Defense Notes

## What battle.js does

`battle.js` is the browser-side controller. It:

- connects to the server through Socket.IO;
- receives and displays game state;
- converts board arrays into WebDataRocks data;
- renders the two tables;
- handles board clicks, Reset, and resizing.

The server decides the game results. `battle.js` only sends actions and displays
the server's response.

## Main constants and variables

- `BOARD_SIZE = 10`: number of game rows and columns.
- `GRID_SIZE = 11`: ten cells plus one coordinate row or column.
- `ROW_LABEL_KEY = "COORDS"`: field used for labels `A-J`.
- `COLUMN_KEYS`: creates column keys for `1-10`.
- symbol constants match the values sent by the server.
- icon constants contain the HTML used instead of symbols.

`ownBoard` and `opponentBoard` store the latest display arrays.

`ownTable` and `opponentTable` store the WebDataRocks objects.

`gameOver`, `isYourTurn`, and `opponentConnected` store simple UI state.

## Selecting the game mode

```js
const requestedMode =
  new URLSearchParams(window.location.search).get("mode");
```

Reads `mode` from a URL such as:

```text
battle.html?mode=multiplayer
```

The game defaults to `ai` if the value is not `multiplayer`.

## Socket.IO connection

### `connectToServer()`

Creates the Socket.IO connection with `io()` and registers event listeners.

When connected, the browser sends:

```js
socket.emit("joinGame", { mode: gameMode });
```

### Events received from the server

- `connectionStatus`: updates the server panel.
- `playerAssigned`: displays Human, Player 1, or Player 2.
- `waitingForOpponent`: shows the multiplayer waiting state.
- `gameState`: receives boards, turn, winner, and connection state.
- `message`: displays game messages.
- `gameOver`: displays the winner.
- `disconnect`: changes the interface to the disconnected state.

### `gameState`

This is the main event. It saves the new state, updates the status panel, and
calls `renderBoards()`.

## Symbols and icons

### `iconHtml(className, src, alt)`

Creates the `<img>` HTML used inside a board cell.

### `formatCellValue(cell)`

Converts server symbols into images:

- `.` becomes the water icon;
- `S` becomes the ship icon;
- `X` becomes the hit icon;
- `o` becomes the miss icon.

The server sends simple data, while the browser chooses how that data looks.

## Converting data for WebDataRocks

### `boardToRows(board)`

Converts a two-dimensional board array into row objects that WebDataRocks can
display.

It also converts row indexes `0-9` into letters `A-J`.

### `coordinateHtml(label)`

Wraps a coordinate letter in a styled, non-game HTML element.

### `createMapping()`

Defines all WebDataRocks fields as strings and gives columns the visible
captions `1-10`.

### `createReport(board, container)`

Builds the complete WebDataRocks report:

- converted board data;
- field mapping;
- flat grid mode;
- no totals;
- calculated table sizes.

## Table size and responsiveness

### `getTableDimensions(container)`

Reads the available table container size.

WebDataRocks needs a minimum internal width, so small tables are rendered at
`580px` and visually scaled down with CSS `transform: scale(...)`.

### `createTableSizes({ width, height })`

Calculates the width of the coordinate column, ten board columns, the header
row, and ten board rows.

### `scheduleBoardRender()`

Waits until the browser finishes its current layout work before rerendering.
It is used after initial loading and browser resizing.

## Rendering the boards

### `renderBoards()`

Renders the own board and opponent board using `renderTable()`.

### `renderTable(...)`

- On the first render, creates a new `WebDataRocks` instance.
- Registers its `cellclick` event.
- On later updates, calls `setReport()` on the existing table.

WebDataRocks provides the table grid and its built-in cell-click event. My
JavaScript provides the board data and decides what a click means.

### `blockCoordinateClicks(container)`

Stops clicks on coordinate headers such as `A-J` and `1-10`.

## Handling clicks

### `handleOwnBoardClick(cell)`

Shows which own-board cell was selected, but does not send an attack.

### `handleOpponentBoardClick(cell)`

Checks:

1. a real board cell was clicked;
2. the game is not over;
3. the opponent is connected;
4. it is the player's turn;
5. Socket.IO is available.

If valid, it sends:

```js
socket.emit("attack", position);
```

The server decides whether it is a hit or miss.

### `getClickedPosition(cell)`

Converts WebDataRocks indexes into game indexes. It subtracts `1` because WDR
uses an extra header row and column.

### `isBoardCell(rowIndex, colIndex)`

Checks that both indexes are between `0` and `9`.

### `getCellName(rowIndex, colIndex)`

Converts indexes into coordinates such as `C5`.

## Status helper functions

### `getOpponentText(state)`

Returns `AI Bot`, `Waiting`, `Player 1`, or `Player 2`.

### `getTurnText(state)`

Returns `Game over`, `Waiting`, `Your turn`, `AI Bot`, or `Opponent's turn`.

## Reset and resize

The Reset button emits `restartGame`. The server creates new board state and
sends it back.

The window `resize` listener schedules another board render so the tables fit
their containers.

At the bottom, `connectToServer()` starts the application.

## Complete frontend flow

1. `battle.js` reads the mode from the URL.
2. It connects to Socket.IO.
3. It emits `joinGame`.
4. The server sends `gameState`.
5. The client converts the boards into WDR rows.
6. WebDataRocks renders both tables.
7. The player clicks an opponent cell.
8. The client emits `attack` with its row and column.
9. The server validates and updates the game.
10. The new `gameState` rerenders both boards.

## Short defense explanation

> `battle.js` is my frontend controller. It connects to the Node.js server
> through Socket.IO, receives game state, converts the board arrays into
> WebDataRocks rows, and renders two responsive tables. A cell click sends only
> its coordinates to the server. The server validates the move and sends the
> updated state back, so the client displays the game but does not control the
> rules.

# Короткі питання для захисту

## Для чого потрібен сервер?

Сервер є головним джерелом правди під час активної гри. Він створює дошки,
розставляє кораблі, перевіряє ходи, керує чергою, визначає попадання,
промахи, знищені кораблі та переможця.

Без сервера можна було б зробити тільки локальну гру в одному браузері. Для
двох гравців сервер потрібен, бо обидві вкладки мають бачити один спільний
стан гри.

Стан не зберігається після refresh, бо немає бази даних. Дані зберігаються в
пам'яті сервера тільки під час активної гри.

## Що таке Node.js, Express і Socket.IO?

Node.js дозволяє запускати JavaScript поза браузером, тобто писати серверну
частину на JavaScript.

Express спрощує створення HTTP-сервера: він віддає HTML, CSS, JS, картинки та
маршрут `/health`.

Socket.IO забезпечує двосторонній live-зв'язок між браузером і сервером. Через
нього клієнт надсилає `joinGame`, `attack`, `restartGame`, а сервер надсилає
`gameState`, `message`, `gameOver`.

## Як працює multiplayer через Socket.IO?

Кожна вкладка отримує свій `socket.id`. Це не `0` і `1`, а унікальний рядок.

У грі ці socket id зберігаються в масиві:

```js
players: [socketIdOfPlayer1, socketIdOfPlayer2]
```

Індекси `0` та `1` означають позиції в масиві, тому:

- `players[0]` = Player 1;
- `players[1]` = Player 2.

Для двох гравців створюється одна спільна кімната, наприклад `game-1`. Обидва
гравці підключаються до цієї кімнати, і сервер надсилає оновлення тільки їм.

## Де використовується WebDataRocks?

WebDataRocks підключений у `battle.html`, а в `battle.js` створюються дві WDR
таблиці: `My board` і `Opponent board`.

Сервер надсилає дошки як масиви, а `battle.js` перетворює їх у рядки об'єктів
для WDR. WDR малює таблицю, а моя логіка визначає, що означають кліки.

WDR відповідає за сітку, клітинки, рендеринг і подію `cellclick`. Правила гри
не є частиною WDR.

## Що таке pivot table і чому використовується flat grid?

Pivot table — це зведена таблиця для аналітики: групування, підсумки,
агрегація даних.

Для Sea Battle це не потрібно, бо мені потрібна проста сітка 10x10. Тому WDR
використовується як `flat` table без totals і grand totals.

## Чому дошка 10x10, але таблиця 11x11?

Ігрова дошка — 10x10: це клітинки `A1-J10`.

Візуальна таблиця — 11x11, бо додається:

- один верхній рядок для координат `1-10`;
- один лівий стовпчик для координат `A-J`.

Координати не є ігровими клітинками.

## Як створюються координати A-J і 1-10?

Колонки `1-10` створюються через `Array.from`.

Рядки `A-J` створюються через:

```js
String.fromCharCode(65 + rowIndex)
```

Код `65` — це літера `A`, тому `0` стає `A`, `1` стає `B`, і так до `J`.

## Чому клітинки квадратні?

Контейнер дошки має `aspect-ratio: 1`. У JavaScript таблиці задається однакова
ширина і висота. Потім `createTableSizes()` задає однаковий розмір рядків і
колонок.

`scale()` використовується для маленьких екранів: WDR рендериться у нормальному
розмірі, але візуально зменшується, щоб не було внутрішнього скролу.

## Як працює Action message?

У HTML є початковий текст:

```html
<strong id="action-message">Attack the opponent board</strong>
```

`battle.js` отримує цей елемент через `getElementById`. Якщо дія неправильна,
клієнт може сам змінити `textContent`. Якщо це атака, клієнт надсилає
`socket.emit("attack", position)`.

Сервер перевіряє хід, формує повідомлення і надсилає:

```js
socket.emit("message", message)
```

Клієнт отримує його:

```js
socket.on("message", (message) => {
  actionMessage.textContent = message;
});
```

## Як змінюється панель стану?

У HTML є елементи з id: `selected-cell`, `action-message`, `server-status`,
`player-status`, `opponent-status`, `turn-status`.

`battle.js` отримує їх через `document.getElementById()` і змінює текст через
`textContent`.

Частина тексту змінюється після кліків, а частина приходить із сервера через
Socket.IO події `gameState`, `message`, `connectionStatus`, `gameOver`.

## Чому є зайві WDR empty cells?

WebDataRocks рендерить не тільки точні клітинки з даними, а цілу spreadsheet
область. Тому після реальної сітки можуть з'являтися внутрішні порожні
клітинки з класом `wdr-empty`.

Вони не є частиною гри. Клік по них блокується на клієнті, щоб вони не
сприймалися як атака.

# Objectives
The web application is designed for the android smartphone, and its aim is to provide to the user an interface with the following objectives:
- Show the current playing game on the smartphone screen.
- Allow the user to input information of the game as the chosen piece for pawn promotion or the name/label of played games.
- Analyze games (current or played in the past).
- Resume non-finished games played in the past.

# Technologies
The web application is designed using the node + SQLite3 + express technology stack.

# Backend
* **[index.js](https://github.com/xXIty/fcup_sistemas_embutidos/blob/main/rpi/pwa/index.js):** This file describes the behavior of the web server. It's responsible of defining the endpoints and mapping them with the corresponding controller function.
* **[backend/backend.js](https://github.com/xXIty/fcup_sistemas_embutidos/blob/main/rpi/pwa/backend/backend.js):** This file defines and implements all of the endpoints controllers. It also creates the connection with the database.

# Fronted
* **[public/index.html](https://github.com/xXIty/fcup_sistemas_embutidos/blob/main/rpi/pwa/public/index.html):** The root of the web app, this file is presented to the user when it reach the '/' web route. It contains two buttons that lead to the '/play' and '/analyze' endpoints respectively.
* **[public/views](https://github.com/xXIty/fcup_sistemas_embutidos/blob/main/rpi/pwa/public/views):** This folder contains all the html templates. A html template is an html file that can be generated just before serving it. This means that the controller can use application data to adapt the resulting html.

* **[public/js](https://github.com/xXIty/fcup_sistemas_embutidos/blob/main/rpi/pwa/public/js):** This folder contains all the javascript required for the html pages.


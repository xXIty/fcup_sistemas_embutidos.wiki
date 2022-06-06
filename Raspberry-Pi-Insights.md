# Raspberry Pi 3 insights

This part of the system is in charge of three key components of the project. These components are:
- Progressive Web App for phone devices. More info in [[Web App]].
- Chess game maintenance. More info in [[Chess game management]].
- Chess engine for game evaluation. More info in [[Chess game management]].

Additionally, a light database (DB) is also used in order for all the components to be able to access the data in parallel.

<p align=center>
<img src="https://user-images.githubusercontent.com/55751459/172218840-844fcc48-6ffc-4396-b405-5eb82f153763.png" width=35% height=35%>
</p>


## Persistence management
As explained previously, the data produced by the system is stored in a database. The database chosen is an SQLite3. This type of database does not need a service running. Instead, it uses a single file that can be accessed at the same time by different programs. The read/write policy allows for concurrent reads and blocking writes. SQLite3 also has a [“Write Ahead Logging” (WAL)](https://www.sqlite.org/wal.html) in order to get concurrent reads and writes. However this has not been considered necessary and therefore not used. The access policy in use allows to consider the DB as the single source of truth (SSOT) for all the data in the system.


## Interconnections

The Raspberry Pi 3 has two communication channels for outer devices. These channels are:
- a Universal Asynchronous Receiver/Transmitter (UART from here on) and
- an http service providing a Progressive Web Application (PWA from here on) to a phone device (Arduino, Apple, etc.).


## Inter process communication

Communication between the Chess game maintenance and the PWA could be implemented polling the DB. However, this approach is computationally expensive. As a better approach, inter process communication has been implemented using Named Pipes. The two use cases of this named pipe are:

- The PWA sends a command to the PIPE whenever the user starts playing a game.
- The PWA sends a piece symbol (q,n,b,r) Whenever a pawn promotion occurs and the user has chosen the piece.


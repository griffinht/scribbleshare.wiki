## Building `board-server` 

`board-server` is a custom HTTP/WebSocket server written in Java 11 using Netty. While it is recommended to use Docker, you may manually build the server with Apache Maven.

#### Docker 

Run `docker-compose up` in the main directory.

#### Manual
- Clone this repository to your local machine
- Run `mvn clean package` in `board-server` to generate server artifact in the newly created `target` folder

Modifying `board-server` will require you to recompile the project and restart the server.

Modifying `board-web-client` only requires you to refresh your browser. If you do not see your new changes, then use `ctrl+F5` to also reset your browser cache.

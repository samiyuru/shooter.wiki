# Simple Multi Player Flight Game with WSO2 Application Server using Jaggery

## This game has been developed mainly based on the following technologies

* [JavaScript JQuery](https://jquery.com/) for client side

* [WSO2 application server](http://wso2.com/products/application-server/) and [Jaggery Framework](http://jaggeryjs.org/) in server side.

> Jaggery is a framework to write webapps and HTTP-focused web services for all aspects of the application: front-end, communication, Server-side logic and persistence in pure Javascript. One of the intents of this framework is to reduce the gap between writing web apps and web services. Importantly, Jaggery is open-source and released under Apache 2.0 - [http://jaggeryjs.org/](http://jaggeryjs.org/)





## Features of the Game

![Game Play Capture](http://imageshack.com/a/img538/4750/dg09ZZ.png)


* Multiple players can connect to the server.

* Players will be automatically divided into two groups.

* All players will be given a common space to play.

* Mouse should be moved to control the flight.

* Mouse click is used to fire.

* Refresh the page to re-spawn.





## High level design

![High level Design](http://imageshack.com/a/img661/4808/Owxwh9.png)

When JQuery Game clients are connected through websockets, each of them are given a GUID by the server for identification. Under that GUID each players details are stored in the server in an in-memory data store.

While the clients are playing the game they send messages to the server. Those messages are routed by the server to the relevant clients through websockets in order to maintain the synchronization.

***

Complete source code can be found [here](https://github.com/samiyuru/shooter)




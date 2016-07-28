Welcome to the orbs.io wiki!

# About
Orbs.io is yet another .io web game you can play in browser. It's really simple and you are free to leave it by any moment.

# How it works?

###Backend: 
:space_invader: 
Server is just a bunch of Spring-beans, PlayerController and User Entity, which are lived in Spring-container. Spring-container is needed for Dependency Injection(dynamic object initialization) + other stuff like multithreading and request preprocessing. So, there are 4 main bean classes and 1 Controller.

Controllers:
* **PlayerController** - socket request handler. He receives data from client, gives it to InputProcessor, and sends every 0.5 seconds response - to client. He handles next actions:
  * login - stores user to Database, adds mage to WorldBean
  * die - gives page with die data gathered from User entity

Beans:
* **World** - singleton bean which stores all the game information. It's like a world itself. He stores all the players info, all the casted spells, all the statistic. This bean is updated every 0.5 seconds(for now) - he receives client input from  it and updates the game.
* **Mage** - player, stores his position, health, mana, currently casted orbs.
* **Spell** - casted by mage spell, stores coordinates, type and hiw mage.
* **InputProcessor** - Client sends to PlayerController his coordinates relative to his screen. PlayerController gives them to InputProcessor, and he processes them from screen-relative to world-relative, stores them to World. InputProcessor also handles keyboard pressed and mouse clicks.

Entities:
* **User** - stores match history, other history statistic.

###Frontend: 
:computer: 
Client - browser - is just a input sender and output painter. All the server collaboration is implemented via sockets. That's it. Client has 2 static stages - **Login** and **Die** actions, 1 dynamic stage - **Mainloop**.

Static actions:

* **Login action**: When user wants to play a game, he just fills the login_form with his only(!) username. Then server receives form, gives a player random position and then initializes the game cycle.  
* **Die action**: When user dies, he gets some session statistic, his match history, and he gets a link to login page.

So, when the game starts, client starts to send iser input to server and draws server response. It's all in the **mainloop**:

1. **Client sends** user input to server via socket:
  * Mouse coordinates - character view angle 
  * Mouse key presses - lmb(cast), rmb (go) 
  * Keyboard buttons - "qwer" which are the different orbs(earth, wind, water and fire)
2. **Client listens** socket - server output, and starts drawing:
  * Character stats - hp, mana, spheres
  * Other character's stats - positions(relative to user's screen), hp, mana, spheres
  * Casted spells - it's positions, type
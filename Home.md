Welcome to the orbs.io wiki!

# About
Orbs.io is yet another .io web game you can play in browser. It's really simple and casual, and you are free to leave it by any moment.

# How it works?

###Backend: 
:space_invader: 
Server is just a bunch of Spring-beans, PlayerController and User Entity, which lives in Spring-container. Spring-container is needed for Dependency Injection(dynamic object initialization) + other stuff like multithreading and request preprocessing. So, to summarize this: there are 1 Controller, 4 main bean classes and 1 entity.

Controllers:
* **PlayerController** - http(login, die actions) and socket(mainloop action) request handler. He gives client static pages and handles actions:
  * index(Get) - returns page with login form
  * login(Post) - stores user to Database, adds mage to World bean, adds an instance of GameSessionProcessor to the container, returns page with GameField 
  * die(Get) - GameSessionProcessor redirects user to this die page with some data(like history, kda, etc..) 

Beans:
* **World** - singleton bean which stores all the game information. It's like a world itself. He stores all the players info, all the casted spells, all the statistic about highscore, etc... This bean is updated every 0.5(for now) seconds. And this bean uses information from GamsSessionProcessor to update himself.
* **Mage** - it's a player, bean stores his position, health, mana, currently casted orbs.
* **Spell** - casted spell by mage(maybe no only by him?), stores coordinates, spell-type and caster(his mage)
* **GameSessionProcessor** - Client sends to socket his: coordinates relative to his screen, key presses, mouse clicks. GameSessionProcessor processes them - from screen-relative to world-relative, then he updates the World. 

Entities:
* **User** - stores User match history, other statistic.

###Frontend: 
:computer: 
Client - browser - is just a input sender and output painter. All the server collaboration is implemented via sockets. That's it. Client has 3 static stages - **Login**, **Game** and **Die**

1. **Login stage**: When user wants to play a game, he just fills the login_form with his only(!) username. Then server receives form, gives a player random position and then initializes the game cycle.  

2. **Game stage**:So, when the game starts, client starts to send iser input to server and draws server response. It's all in the **mainloop**:

  1. **Client sends** user input to server via socket:
    * Mouse coordinates - character view angle 
    * Mouse key presses - lmb(cast), rmb (go) 
    * Keyboard buttons - "qwer" which are the different orbs(earth, wind, water and fire)
  2. **Client listens** socket - server output, and starts drawing:
    * Character stats - hp, mana, spheres
    * Other character's stats - positions(relative to user's screen), hp, mana, spheres
    * Casted spells - it's positions, type

3. **Die stage**: When user dies, he gets some session statistic, his match history, and he gets a link to login page.
Welcome to the orbs.io wiki!

# About
Orbs.io is yet another .io web game you can play in browser. It's really simple and you are free to leave it by any moment.

# How it works?

###Backend: 
:space_invader: 

###Frontend: 
:computer: 
Client - browser - is just a input sender and output painter. All the server collaboration is implemented via sockets. That's it. 

So, when the game starts, client starts sending to socket:
* Mouse coordinates - character view angle 
* Mouse key presses - lmb(cast), rmb (go) 
* Keyboard buttons - "qwer" which are the different orbs(earth, wind, water and fire). 

Then client receives response from server, which includes:
* Character stats - hp, mana, spheres
* Other character's stats - positions(relative to user's screen), hp, mana, spheres
* Casted spells - positions, type
.. and starts drawing, then the cycle repeats while user is alive.

Things outside request\response cycle are login action and die action.
When user wants to play a game, he just fills the form with his only(!) username. Then server receives form, gives a player random position and then initializes the game cycle.
When user dies, he gets some statistic, his match history with statistic too, and he gets link to login page.
# Welcome to the Sticks project wiki

I play a game called sticks with my son, and I constantly lose.  It's such a simple game you would think I would be able to win half the time but nope, not me. 

That constant losing gave me the motivation to "write" a computer program to play the game on my behalf. I put the word write in quotes for a reason.  Traditionally, the strategy and logic to play a game was programmed into the computer and then the computer would just follow out those instructions.  Given my win percentage, taking this tactic would have been a huge mistake.  

Instead, I chose to write a program that could teach itself to play.  Machine Learning is a bit different from traditional algorithms.  With machine learning, you program the rules for the game and the computer learns a strategy on it's own.   

This project is based on a style of reinforcement learning called Q-Learning.  The technique based on the Bellman equation using a Markov decision process.  The long and short of that sentence is that, the computer plays itself developing a strategy over time. 

Engineering is what I call the science of the art of balance. Things to balance include how much of the past should I remember, how much weight should I give my current move vs past moves, how often should I be exploring new moves vs relying on old moves.  

The people over at DeepLizard.com do an AMAZING job explaining and going over all these concepts. I strongly recommend you check them out [here](https://deeplizard.com/learn/video/nyjbcRQ-uQ8).
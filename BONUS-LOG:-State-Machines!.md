Let's talk about state machines, or at least state machines in the games I've made!

In a lot of situations it's important to track what kind of state a character or object is in when developing a game. If I'm making a fighting game, I need to control what the player does based on their current actions. It's a lot easier to avoid endless if else nightmare sequences by using a state machine!

A finite state machine keeps track of a single "state" an object can be in and allows that state to handle its behavior. When that state needs to transition, the state machine handles that too. I'll go over the version in this fighting game!

![A picture of the state machine's code.](https://github.com/user-attachments/assets/5ffec05b-5558-4d9d-9044-22cf1e05daf7)

Each character has a state machine node that keeps track of the player's current state. When the state has to change, the state machine node has a method for changing states! It also calls the enter, exit, update and fixedupdate methods for the state. This means that for each individual state, I can code in different behavior in that state's methods without having to worry about any behavior other states might have!

![A screenshot of the nodes for a character, including the state machine.](https://github.com/user-attachments/assets/67cf1b18-c9e4-4706-90dc-6e04cb1f5689)

It's a little more flexible than that, though. Each state has its own script, but I often have these states inherit from generic states to let them share properties. For example, I have a grounded normal attack state that all grounded normal attacks inherit from! That way, I only need to change one or two things to make a new attack in the actual state code. I also give every state tags, so other parts of game logic can check what type of state a character is in and make decisions based on that.

![A gif of gameplay from this fighting game.](https://i.imgur.com/b7AHkli.gif)

The end result is that characters can seamlessly transition from one state to the next, and I never have to worry about garbled interactions messing up one part of a player's actions from a different action entirely.

State machines are useful for a ton of other stuff, too! In some VR games I worked on recently, I used a very similar state machine to handle enemy behavior! Instead of polling player input, most states depend on the enemy character's positioning and some really basic logic. These enemies really only have a couple of states each, unlike a fighting game character, but it's been useful.

![Enemies from a VR game I worked on.](https://github.com/user-attachments/assets/e89035d3-2fb7-4a7d-a54f-93fa9bc93f85)

Ultimately figuring out how to program a finite state machine -- especially one that's right for whatever you're working on -- is crazy useful. I would recommend it for sure!! Later!
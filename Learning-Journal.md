### General Notes
- Martin Fowler's Refactoring book, highly recommended. Domain-driven Design, another one.
- interesting concept: "refactor until new code goes in cleanly", i.e. there's an end in sight. don't just refactor for a dedicated period of time because you could do that forever. with this specific goal in mind you know when to stop. you don't need to waste time refactoring code that you're never going to modify anyhow.
- when you spend time/cognitive effort figuring out what code does, put that learning back into the code! clarify with a small refactoring
- a "long method" isn't necessarily due to lots of lines of code, but more about how many different responsibilities it has
- Ted's four modes of refactoring:
  - clarify (tiny refactoring i.e. method boundary)
  - clean (tidy code to improve design i.e. class boundary)
  - prepare (clear the way for new functionality)
  - apply learning (put knowledge back in code)
- mixed levels of abstraction is a smell (i.e. one or two method calls to delegate some details, and then beside that a more detailed technical operation)
- when you're extracting a method and finding it really hard to come up with a name for that method, it's a signal that perhaps you're extracting too much at once
- don't fret too long over names! pick a name that's _better_, not necessarily perfect. you can always iterate


### [Lab 1](https://github.com/tedyoung/mycmt1-blackjack-am-200927)
- Download and look at Card, Deck, Game classes. Identify "long methods" and explain why they are long.
- Lab 2: refactor the Game class in above, using "Extract Method" technique. 
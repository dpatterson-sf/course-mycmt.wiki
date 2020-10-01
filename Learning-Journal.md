# Day 1
Notes:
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
- [Lab 1](https://github.com/tedyoung/mycmt1-blackjack-am-200927): Download and look at Card, Deck, Game classes.
  Identify "long methods" and explain why they are long.
- Lab 2: refactor the Game class in above, using "Extract Method" technique.


***

# Day 2
Notes:
- Code smell: Primitive Obsession (over-using primitive types to represent your problem domain concepts)
- represent your constraints with TYPES!
  - `int stock` doesn't explain what the limits are (can it be negative? over 100000?)
  - stringly typed code haha
- provide meaningful names with a Value Object (i.e. account numbers, zip codes, coordinates, datetime, etc)
- Lab 3: create a Suit enum and replace the string usage in the Card class
- you might put in some scaffolding that's only there to keep your tests green that you'll delete later when you get to your final refactoring goal. but this is a good idea because you might not finish your goal in one go, so you could actually ship a release
that still contains the scaffolding
  - when i refactored the Suit thing, i had everything in the air...had to fix 3 classes at once. when he did it, he added a constructor
    to Suit and used it in Card, that allowed him to only have to change the Card class. eventually that might go away and come to
    what i had, but say there was 20 classes involved...i'd be toast while he could still compile, test, ship, etc. he was able
    to stop at any time, whereas i had to finish all the things.
- Code smell: Feature envy. asking an object for information and doing calculations with it when it probably belongs in the class
- touched on class responsibilities, collaborators, and where to put business logic. we usually want to put the data and the
  behaviour in the same class, so that your business logic isn't scattered.

***

# Day 3
Notes:
- don't test private methods (i.e. they should be indirectly tested through the public method tests)
- when you extract a class out of another, usually the private implementation details become part of the public API of this new smaller class so then you'll have to cover this in tests
- Refactorings: Encapsulate Collection and Extract Class. we touched on Extract Class yesterday with the Value Objects
- Lab: refactor out a Hand class from the blackjack game
- pretty light day. mostly went over IntelliJ's automated refactorings. they're super useful. mostly covered extract method, extract parameter, and move instance method.

***

# Day 4
Notes:
- "always be naming things"
- dummy/stub/fake/spy/mock -- spies and mocks are more about behaviour, dummy/stub/fake are more state-based. sometimes mocks can be and anti-pattern, and can hide a complexity problem. i.e. if you have to mock something because its interface has 17 methods and you only need 2, then maybe that's a design problem. but with the mocks in place, you might not be incentivized to fix this design problem (and it would affect you in other areas other than just the tests)
- TDD: one of the most important parts of the process is figuring out how you're going to validate that your new feature works. if you just work on your feature without having that in mind, it's probably going to be hard to jam in a test after the fact.
- never trust a test that hasn't failed. i.e. it might not actually be testing your issue! (did it even run? haha)
- when you write a failing test, confirming that it fails as you'd expect is a good exercise in understanding your code
- TDD code tends to be smaller and simpler, since you don't tend to preemptively code around a bunch of edge cases that may not apply, etc. not sure if i 100% agree with this...but i like the sentiment
- TDD: we'll get there. if there's a test that says it needs to be done, we'll get it green. but you won't get any more than that.
- Lab: add `bet(int)` method to wallet
- long day...doing TDD on these contrived examples doesn't feel super enlightening
# Day 1
- working through some of: https://moretestable.com/part2/lab-setup/
- talked about "hexagonal architecture", as opposed to those layered diagrams
- basically think about boundaries...separate I/O and serialization/deserialization from your core business logic
- did some refactoring to remove methods that weren't part of the core business logic
  - changed references to instance variables to use a getter
  - made these methods static
  - now they can me moved to an appropriate spot (adapter class in our case)
- that's all I can think of at the moment

# Day 2
- not part of the course, but we're talking about "what is the service layer?"
  - i.e. a service for a bank program might do something like transfer money from one account to another
  - the accounts would be in the core domain, but this matching deposit/withdraw amounts might be something external
  - that wouldn't live in an adapter though, since it's still something that the core code should provide...I didn't quite sum this up exactly, but I think you get the point
- work on the Game class. it's kinda a mini state machine, so fits the passive core domain model well
- 1 take-away from hex arch: all I/O goes in an adapter!
  - this hugely simplifies the domain code, but also makes it more testable
  - i.e. your tests can now drive the I/O
- thinking about collaborators:
  - i.e. Game has a deck, and hands. do we want to be able to sub in hands? sub in a deck? who owns the lifecycle of the collaborators?
  - we went with subbing in the deck -- injected it as a dependency of Game
- when it's unclear where to put your new behaviour -- maybe there's room for a design improvement

# Day 3
- adapters should not hold onto domain objects with mutable state. state should (usually, maybe always) be held in the service
- we're going to skip that for now because we don't want to go through the whole service implementation right now
- questions:
  - is there an issue with having to hand-pick all the dependencies in these tests? controller needs a game, game needs a deck, deck needs cards
  - /comment: springboot seems a bit string obsessed!
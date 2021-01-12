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
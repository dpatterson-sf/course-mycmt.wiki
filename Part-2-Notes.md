# Day 1
- working through some of: https://moretestable.com/part2/lab-setup/
- talked about "hexagonal architecture", as opposed to those layered diagrams
- basically think about boundaries...separate I/O and serialization/deserialization from your core business logic
- did some refactoring to remove methods that weren't part of the core business logic
  - changed references to instance variables to use a getter
  - made these methods static
  - now they can me moved to an appropriate spot (adapter class in our case)
- that's all I can think of at the moment
# lld-patterns-java

Ten Low-Level Design systems, plus the GoF design-pattern fundamentals behind them, implemented in Java as part of a structured SDE-2 interview preparation plan. Every system is designed *and* coded end to end — not just diagrammed — following the same five-step framework each time.

**Status:** planned — not yet started. Begins on Day 100 of the plan.

## The LLD Framework

Every system in this repository is built by working through the same five steps, in order:

1. **Clarify requirements** — what's actually in scope, before assuming anything.
2. **Identify core objects** — turn the requirements' nouns into candidate classes.
3. **Define relationships and sketch a class diagram** — composition vs. inheritance, associations, multiplicities.
4. **Apply patterns deliberately** — a pattern should solve a specific requirement, never be bolted on just to show it off.
5. **Code the core** — class skeletons, key relationships, and at least one or two fully-implemented representative methods.

## Design Patterns

Implemented as standalone exercises in `design-patterns/`, ahead of the systems that apply them:

- [ ] Singleton — Double-Checked Locking, then the *Effective Java*–recommended Enum Singleton
- [ ] Factory Method
- [ ] Builder
- [ ] Decorator — a coffee-pricing example (`Espresso` base + `Milk`/`Caramel`/`Whip` decorators)
- [ ] Composite — sketch, a `Folder` containing both `File`s and other `Folder`s
- [ ] Observer — a `WeatherStation` subject pushing to multiple `Display` subscribers, built via TDD
- [ ] Template Method — sketch, a `DataProcessor` (`readData()` → `process()` → `writeData()`)
- [ ] Strategy, State, Command, Chain of Responsibility, Adapter, Facade, Proxy — covered conceptually, then applied for real inside the systems below rather than as separate standalone demos

## The 10 Systems

| # | System | Core Pattern(s) | Concurrency-Tested |
|---|---|---|---|
| 1 | Tic-Tac-Toe | — (framework warm-up) | No |
| 2 | Vending Machine | State | No |
| 3 | Parking Lot | Composition over inheritance | ✅ Yes |
| 4 | Library Management System | — (search/reservation separation) | No |
| 5 | ATM Machine | State, Chain of Responsibility | No |
| 6 | Elevator System | State, SCAN/LOOK dispatch | No |
| 7 | Splitwise | Strategy (splits), Greedy (settlement) | No |
| 8 | BookMyShow (Ticket Booking) | — (seat locking) | ✅ Yes (pessimistic vs. optimistic) |
| 9 | Food Delivery System | Strategy (partner matching) | No |
| 10 | Hotel Booking System | — (async vs. sync inventory) | No |

## Structure

```
lld-patterns-java/
├── design-patterns/
├── tic-tac-toe/
├── vending-machine/
├── parking-lot/
├── library-management/
├── atm-machine/
├── elevator-system/
├── splitwise/
├── bookmyshow/
├── food-delivery/
└── hotel-booking/
```

Each system's folder holds the implementation, a hand-sketched class diagram, and a short README noting the requirements that were clarified before design began.

## Stack

- Java 21
- JUnit 5 (concurrency and behavior tests)

## Getting Started

*(Build/run instructions for each system will go here once implementation begins.)*

## Related

- [`dsa-java`](https://github.com/srisuryakumarm/dsa-java) — the DSA foundation this design work builds on
- [`scalable-ecommerce-platform`](https://github.com/srisuryakumarm/scalable-ecommerce-platform) — where several of these same patterns (Strategy, circuit-breaker-adjacent resilience thinking) show up again at system-design scale

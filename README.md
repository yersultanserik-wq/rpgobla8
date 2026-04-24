# RPG Design Patterns Project — HW7 & HW8

Java RPG project with behavioral GoF design patterns implemented through dungeon and tower gameplay scenarios.

## Implemented Homework Blocks

### Homework 6 — Chain of Responsibility + Command
The previous homework is preserved in the project and remains part of the existing combat flow.

Main packages:
- `com.narxoz.rpg.chain`
- `com.narxoz.rpg.command`

### Homework 7 — The Cursed Dungeon: Boss Encounter System
Patterns implemented:
- **Strategy**
- **Observer**

HW7 adds a multi-phase boss encounter where the boss changes its combat behavior during battle. The encounter engine publishes battle events, and independent observers react to those events.

Main packages:
- `com.narxoz.rpg.strategy`
- `com.narxoz.rpg.observer`
- `com.narxoz.rpg.combatant`
- `com.narxoz.rpg.engine`

Key classes:
- `CombatStrategy` — strategy interface for damage and defense behavior
- `BalancedStrategy`, `AggressiveStrategy`, `DefensiveStrategy`, `EnragedStrategy` — concrete strategies
- `GameObserver` — observer interface
- `GameEvent`, `GameEventType` — event model
- `GameEventPublisher` — publisher mechanism
- `BattleLogger`, `AchievementObserver`, `PartySupportObserver` — observer implementations
- `DungeonBoss` — adaptive boss that switches strategy by phase
- `DungeonEngine` — round-based boss encounter runner
- `EncounterResult` — battle result data class

### How Strategy is used in HW7
The boss and heroes use interchangeable combat strategies. The boss starts with one strategy and automatically changes it when HP thresholds are crossed.

Example logic:
- high HP — balanced behavior
- mid HP — aggressive or defensive behavior
- low HP — enraged behavior

This demonstrates runtime behavior switching without changing the boss class itself.

### How Observer is used in HW7
Battle events are published through `GameEventPublisher`. Observers are independent systems that subscribe and react to events.

Example events:
- attack landed
- hero low on HP
- boss phase changed
- hero defeated
- encounter finished

This keeps the battle engine decoupled from logging, achievements, and support logic.

---

### Homework 8 — The Haunted Tower: Ascending the Floors
Patterns implemented:
- **State**
- **Template Method**

HW8 adds a tower-climbing system where heroes move through floors, fight monsters, face traps, rest, and carry internal states that affect combat behavior.

Main packages:
- `com.narxoz.rpg.state`
- `com.narxoz.rpg.floor`
- `com.narxoz.rpg.tower`
- `com.narxoz.rpg.combatant`

Key classes:
- `HeroState` — state interface
- `NormalState`, `PoisonedState`, `StunnedState`, `RageState` — concrete hero states
- `TowerFloor` — abstract template class
- `MonsterFloor`, `TrapFloor`, `RestFloor` — concrete floor types
- `FloorResult` — floor result data class
- `TowerRunner` — tower execution logic
- `TowerRunResult` — tower run result data class
- `Monster` — enemy used in tower floors

### How State is used in HW8
Each hero has a current `HeroState`. The state changes how the hero deals or receives damage and can transition during the run.

Example states:
- `NormalState` — default behavior
- `PoisonedState` — damage over time / reduced performance
- `StunnedState` — limited action
- `RageState` — stronger attack under low HP

This demonstrates object behavior changing through internal state instead of large conditional blocks.

### How Template Method is used in HW8
`TowerFloor` defines the fixed floor algorithm:

```java
announce();
setup();
resolveChallenge();
awardLoot();
cleanup();
```

Concrete floor subclasses provide specific behavior while preserving the same high-level algorithm.

Example floors:
- `MonsterFloor` — combat challenge
- `TrapFloor` — trap or hazard challenge
- `RestFloor` — recovery floor

This demonstrates how subclasses customize steps of an algorithm without changing its structure.

---

## Project Structure

```text
src/com/narxoz/rpg/
├── Main.java
├── chain/          # HW6 Chain of Responsibility
├── command/        # HW6 Command
├── strategy/       # HW7 Strategy
├── observer/       # HW7 Observer
├── engine/         # HW7 boss encounter engine
├── combatant/      # HW7/HW8 combat entities
├── state/          # HW8 State
├── floor/          # HW8 Template Method floors
└── tower/          # HW8 tower runner
```

---

## How to Compile and Run

### Windows PowerShell

```powershell
javac -d out (Get-ChildItem -Recurse -Filter *.java src | ForEach-Object { $_.FullName })
java -cp out com.narxoz.rpg.Main
```

### Git Bash / macOS / Linux

```bash
javac -d out $(find src -name "*.java")
java -cp out com.narxoz.rpg.Main
```

---

## Expected Demo Output

The `Main` class runs demo scenarios for:

1. HW7 boss encounter system
2. HW8 haunted tower run

The console output should show:
- combat rounds
- strategy changes
- observer notifications
- hero state changes
- floor-by-floor tower progression
- final encounter / tower results

---

## Design Pattern Summary

| Homework | Pattern | Purpose |
|---|---|---|
| HW6 | Chain of Responsibility | Pass defense/damage handling through a chain |
| HW6 | Command | Encapsulate battle actions as command objects |
| HW7 | Strategy | Swap combat behavior dynamically |
| HW7 | Observer | Notify independent systems about battle events |
| HW8 | State | Let hero behavior change based on internal condition |
| HW8 | Template Method | Define fixed floor algorithm with customizable steps |

---

## Notes

- The project is written in plain Java.
- No external libraries are required.
- Compiled files in `out/` should not be committed to GitHub.
- `.class` files should stay ignored through `.gitignore`.

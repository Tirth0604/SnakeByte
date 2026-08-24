# Ubiquitous Language

## Game Entities

| Term | Definition | Aliases to avoid | In code |
| ----------- | ------------------------------------------------------- | --------------------- | -------------------------- |
| **Snake** | The player-controlled entity that grows by eating food. | Player, worm | `Snake` — `game.h:21` |
| **Food** | Items on the board that the Snake consumes to grow. | Fruit, apple, pellet | `food` — `game.h:54` |
| **Special Food** | A rare item that grants extra points or effects. | Bonus fruit, power-up | `specialFood` — `game.h:55` |
| **Poison Food** | A harmful item that reduces score or shrinks the Snake. | Bad apple, toxic food | `poisonFood` — `game.h:56` |
| **Shield** | A temporary protective state or item for the Snake. | Armor, invincibility | `shield` — `game.h:57` |
| **Obstacle** | A static board element that causes a collision if hit. | Wall, barrier | `obstacles` — `game.h:87` |
| **Board** | The playable area where the game occurs. | Screen, grid, map | *(absent)* |

## Mechanics & State

| Term | Definition | Aliases to avoid | In code |
| ----------- | ------------------------------------------------------- | --------------------- | -------------------------- |
| **Score** | The numerical representation of the player's progress. | Points | `score` — `game.h:58` |
| **High Score** | The best score achieved across multiple game sessions. | Best score, top score | `highScore` — `game.h:98` |
| **Direction** | The current vector of the Snake's movement. | Heading, orientation | `Direction` — `game.h:19` |
| **Collision** | An event where the Snake hits an obstacle, a wall, or itself. | Crash, impact | `crashPosition`, `wallCrash` — `game.h:81` |
| **Tick** | A single step of the game loop where state is updated. | Frame, update cycle | `update()` — `game.h:124` ⚠ |

## Example dialogue

> **Dev:** "When a **Collision** happens, does the game end immediately?"
> **Domain expert:** "Yes, unless the **Snake** has a **Shield** active. If the shield is active, the snake just bounces off the **Obstacle** or wall."
> **Dev:** "What about **Poison Food**?"
> **Domain expert:** "That doesn't cause a **Collision**. It just reduces the **Score** and shrinks the **Snake**."

## Flagged ambiguities

- "Screen" was used to refer to both the terminal UI rendering engine and the logical **Board**. In the code, `Screen` is a rendering class, while the domain talks about the "Board".
- "Crash" and "Collision" are used interchangeably in the codebase (`wallCrash`, `crashPosition`). **Collision** is preferred.

## Code drift

| Canonical term | Called in code | Location | Note |
| -------------- | -------------- | --------------------- | ------------------------------------------------------------- |
| **Collision** | `Crash` | `game.h:81` | Variables use `wallCrash` and `crashPosition`. |
| **Board** | *(absent)* | — | The playable area is implicit; code uses `Screen` bounds. |
| **Tick** | `update` | `game.h:124` | Loop steps are referred to as ticks, but code just calls `update()`. |

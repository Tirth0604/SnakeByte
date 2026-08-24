# Code Smells Report (main)

| Smell | Severity | Confidence | Location | Description |
|-------|----------|------------|----------|-------------|
| **Global Variables** | High | C4 | `implementation.cpp:19-33` | Global state is used for emojis (`SNAKE_HEAD`, `FOOD_EMOJI`), making them hard to encapsulate or configure per game instance. |
| **Large Class** | Medium | C3 | `game.h:51` | `Game` class has too many responsibilities (rendering, input handling, logic, file I/O). |
| **Long Method** | High | C4 | `implementation.cpp:602` | `Game::update()` is likely too long and handles too many distinct updates (snake, food, shield, poison, obstacles). |
| **Magic Numbers** | Medium | C4 | `game.h:77-80` | Hardcoded values like `SPECIAL_FOOD_DURATION = 10` are scattered instead of being configuration parameters. |
| **Feature Envy** | Low | C2 | `implementation.cpp:800` | `Game::draw()` seems to heavily rely on `Screen` class methods, essentially doing the rendering work that `Screen` should do. |
| **Shotgun Surgery** | High | C3 | `game.h:21` | Adding a new feature (like Poison Food or Shield) requires modifying multiple places in `Snake` and `Game` classes. |
| **Data Clumps** | Medium | C4 | `game.h:23` | `pair<int, int>` is repeatedly used for coordinates (body, food, obstacles). A `Point` or `Vector2` struct should be extracted. |

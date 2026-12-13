# Maze Chase Simulation with Stacks and Queues

A console simulation of a Pac-Man style maze game in C++, built on a hand-written linked list, stack and queue (no STL stack or queue).

Coursework for **Data Structures** (Assignment 1), Computer Engineering, Harran University, Spring 2021–2022.

## Rules

- The game runs on a 25×25 map read from `pacman.txt`, with a 600-second clock. Each step costs 1 second.
- The player moves automatically, trying up, right, down and then left, and prefers cells that still have a disk.
- Fruit adds 5 seconds and sends the ghosts to a waiting area.
- Collected fruit goes into a **queue** and reappears in the same order as more disks are collected.
- Hitting a ghost costs 10 seconds. The third hit ends the game.
- Collecting every disk before time runs out wins.

| Map value | Meaning |
|-----------|---------|
| `0` | Wall |
| `1` | Disk / path |
| `2` | Fruit |
| `3`, `4`, `5` | Ghosts with different movement patterns |
| `9` | Player |

## Files

The source is in `200504072_Ahmed_Tabso_Odev1 (1)/200504072_Ahmed_Tabso_Odev1/`.

| File | Purpose |
|------|---------|
| `main.cpp` | Game loop, map loading and logging |
| `PacmanAndFruitAndGhost.h/.cpp` | Player, ghost and fruit logic |
| `StackAndQueue.h/.cpp`, `List.h/.cpp`, `Node.h` | Data structures |

The assignment brief (Turkish PDF) is in `veri_yapilari_odev1/`.

## Build and run

```bash
cd "200504072_Ahmed_Tabso_Odev1 (1)/200504072_Ahmed_Tabso_Odev1"
g++ main.cpp -o maze
./maze
```

The program prints the map at every step and writes the positions of the player, ghosts and fruit to `pacmanKonum.txt`, `hayaletKonum.txt` and `meyveKonum.txt`. On the supplied map the player collects 192 of 413 disks before the third ghost collision.

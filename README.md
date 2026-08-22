# ⚔️ C++ RPG Battle Simulator

A console-based turn‑by‑turn RPG where you fight procedurally generated enemies, level up, buy gear, and survive until the final level.

## 📖 Overview
You control a hero who encounters random enemies. Each battle you can **Attack**, **Flee**, **Bide** (gain a boost), **Insult** (lower enemy attack), or **Brace** (raise defense). Earn experience and gold, level up to increase your stats, and visit **Roscoe’s Shop** to buy permanent upgrades and healing potions.

The game has three difficulty levels (Easy / Medium / Hard), which determine the enemy pool and the level required to win.

## ✨ Features
- **Turn-based combat** with player and enemy actions.
- **Enemy AI** that adapts based on health and stats (Brace, Bide, Insult).
- **Leveling system** – stats increase on level up, and XP unlocks new levels.
- **Shop** – buy Attack/Defense drinks, weapons (Sword, Axe), armor (Shield, Chest Armor), and health potions of three sizes.
- **Temporary buffs/debuffs** – Bide doubles attack, Brace boosts defense, Insult lowers enemy attack.
- **Random enemy generation** – over 10 enemy types (beta/alpha) with varied stats.
- **Clean OOP design** – inheritance, polymorphism, smart pointers, and enum classes.

## 🛠️ Tech Stack
- **Language:** C++17
- **Standard Library:** STL (vector, memory, algorithm, iostream)
- **Randomisation:** Custom `Random` wrapper (requires `Random.h`)

## 🚀 How to Run
1. Clone the repository.
2. Ensure `Random.h` is in the same directory (provides `Random::get()`).
3. Compile with a C++17 compiler, e.g.:
   ```bash
   g++ -std=c++17 InheritanceGame.cpp -o rpg

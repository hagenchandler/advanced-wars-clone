Advanced Wars Game Engine (C++ Console Application)

This repository contains a simple, object-oriented C++ console application that simulates the core logic and mechanics of a turn-based strategy game, inspired by the Advance Wars series.

The project is designed to showcase C++ fundamentals, advanced data structures, and algorithmic logic, particularly focusing on effective unit movement and resource management.
🚀 Key Technical Features

This engine utilizes several important C++ features and design patterns:
1. Advanced Pathfinding (BFS)

Movement is not based on simple distance, but on terrain cost, a critical feature in Advance Wars.

    The GridMap::getReachableTiles method implements a Breadth-First Search (BFS) algorithm to accurately calculate every tile a unit can reach within its moveRange, respecting different movement costs (e.g., Forests cost more, Mountains are impassable).

2. Object-Oriented Design (OOP)

    Unit vs. UnitStats: Separates the static (unchanging) unit data from the dynamic (instance) data.

    GridMap: Centralized controller for map state, unit positions, and interactions.

    GameManager: Handles high-level control flow, turn phases, and win conditions.

3. Data Structures and Memory Management

    Singleton Pattern (StaticUnitDatabase): Ensures that there is only a single, globally accessible instance of the core unit statistics, preventing duplicate data loading.

    Smart Pointers (std::shared_ptr<Unit>): Used within the GridMap to automatically manage the memory lifetime of units. When a unit is destroyed (HP <= 0) and removed from the map's collection, the smart pointer ensures its memory is safely deallocated, preventing memory leaks.

    STL Containers: Extensive use of std::map, std::vector, and std::queue for efficient game state storage and algorithm implementation.

How to Compile and Run

This project can be compiled using any standard C++ compiler (like g++ or clang).

    Save the file: Ensure the core game logic is saved as game_data_structures.cpp.

    Compile: Use the following command in your console:

    g++ game_data_structures.cpp -o aw_engine -std=c++17

    Run:

    ./aw_engine

Console Commands

The game is played by typing commands at the prompt (P1 > or P2 >).

Command     Arguments           Description

map         None                Displays the current map grid and a summary of all units.

move        [unitId] [x] [y]          Moves the unit to the specified (x, y) coordinates, respecting movement range and terrain cost.

attack      [aId] [dId]             Initiates combat between attacker (aId) and defender (dId). (Must be adjacent).

capture     [id]                  Allows Infantry unit to capture a property (City or HQ) at its current location.

recruit     [1/2] [x] [y]             Purchases a new unit (1=Infantry, 2=Tank) on an owned property.

endturn     None                Ends the current player's turn, awarding income and resetting unit actions.

help        None                Displays the list of available commands.


Design Goals (Learning Objectives)

This project was developed with the goal of mastering:

    Algorithmic Pathfinding: Implementing BFS on a weighted grid.

    Robust State Management: Handling turn transitions, income, and win conditions.

    Modular C++ Code: Utilizing strong typing (enum class) and proper encapsulation (classes/structs).

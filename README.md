🏰 Castle Defense - Tower Defense Game

A sophisticated Java-based tower defense game with strategic gameplay, object-oriented architecture, and real-time resource management. Defend your castle against waves of enemies using tactical defenses and intelligent resource allocation.

🎮 Game Overview

Castle Defense is a strategic tower defense game where players must defend their castle from increasingly difficult waves of enemies. Manage resources, build defenses, and strategically place towers to prevent enemies from reaching your castle.
🎯 Victory Condition

Destroy all enemy units before they reach your castle.
❌ Defeat Condition

If 50% or more of the total enemy power reaches the castle.
🛠️ Core Features
🏗️ Defense Systems

    Fast Towers: High fire rate, low health

    Power Towers: Low fire rate, high health

    Anti-Air Defense:

        Basic model: 60% hit probability

        Advanced model: 80% hit probability

    Speed Traps: 50% speed reduction (temporary)

    Land Mines: Permanent traps triggered by first enemy

🎯 Enemy Types

    Infantry: Basic enemy units following predetermined paths

    Tanks:

        Double the size of infantry

        Can attack defenses while moving

        High health pool

    Aircraft:

        Random spawn based on difficulty

        High speed

        Can attack entire rows/columns

        Intelligent targeting for maximum damage

📊 Game Management

    Resource System: Auto-generating coins with concurrent management

    Difficulty Levels: Increasing challenge with each round

    Map System: Predefined maps with serialization support

    Real-time Display:

        Coin balance

        Castle health

        Enemy count

        Round timer

        Current difficulty
 ⚙️ Key Technologies

    Java 17+: Core programming language

    Object-Oriented Design: SOLID principles

    Concurrency: Thread-safe resource management

    Serialization: Map and game state persistence

    Pure Java Graphics: No external libraries

📝 Code Standards

    Clean, maintainable code with proper documentation

    Regular commits with meaningful messages

    Extensible architecture for future enhancements

    Proper error handling and validation

🎯 Gameplay Features

🗺️ Map & Level Design

    Rectangular game map with predefined paths

    Designated construction zones for defenses

    Multiple difficulty settings

    Progressive enemy waves

⚡ Real-time Features

    Dynamic enemy movement

    Tower targeting and firing

    Resource generation and spending

    Health and status tracking

    Visual feedback for all actions       
🤖 Advanced AI

    *A Pathfinding**: Intelligent enemy movement

    Smart Targeting: Enemy AI for optimal attack paths

    Adaptive Difficulty: Dynamic challenge adjustment

🎨 Enhanced Visuals

    Smooth Animations: Fluid tower rotation and targeting

    Particle Effects: Shooting animations and explosions

    Camera Controls: Zoom in/out functionality

    Continuous Movement: Non-block based smooth motion    
        

# AI Technical Design Document – Stumble Guys

**Author:** Owen Stas  
**Reviewed by:** Ivo Bergen

**Date:** 06-03-2026  
**Version:** 1.1  

**Purpose:**  
To challenge the player and make the level more interesting. Bots patrol, jump on platforms, interact with obstacles, and race the player.

---

# 1. Overview

### Description

- **AI architecture**  
  Explains how the AI functions and what the different scripts do at a basic level.

- **AI movement logic**  
  Describes in more depth how the AI determines its path.

- **Physics and NavMesh integration**  
  Explains the physics of platforms and how the bot interacts with them.

- **Jump system**  
  Describes the jump system and its quirks.

- **Respawn system**  
  Explains the bot's integration with the respawn system.

- **Bot randomizer parameters**

---

# 2. AI Architecture

The AI spawns at the start of the level. After spawning, it wakes up, starts the walking animation, and checks the **AI Move NavMesh script**, which determines the first location the bot moves toward.

When the AI finds a valid path to the the location, the path becomes influenced by the **Bot Randomizer script**.

The purpose of this script is to introduce small mistakes in the path so the bot behaves more like a human player.

The randomizer script also determines:

- Maximum speed
- Minimum speed
- Bot acceleration

When the AI reaches the goal:

- It removes itself from the level
- It adds a score to the top UI

If **50% of the bots reach the end of the level**, the player loses the game.

---

# 3. AI Movement Logic

The AI uses a **NavMeshAgent** and a baked **NavMeshSurface** to move through the scene and determine a path.

The path is calculated using **points placed in the scene**. These points are stored in an **array**, and the AI cycles through them.

Originally, the jumping system used **generated NavMesh links** with a chance to fail. This allowed bots to sometimes fail jumps intentionally.

However, while this worked with placeholder models, it caused issues with **character animations**, so the system was replaced.

The current system works by:

1. Turning **off the NavMeshAgent during jumps**
2. Performing the jump movement manually
3. Re-enabling the NavMeshAgent after landing

This is why the **NavMesh movement script contains `StartJump()` and `EndJump()` functions**.

While jumping:

- The NavMeshAgent is disabled
- The bot moves smoothly to the platform

---

# 4. Physics & NavMesh Integration

The level contains multiple **moving objects** that both the player and the bots must jump across.

To ensure the AI behaves correctly:

- The bot **parents itself to moving platforms**
- This allows the bot to move together with the platform

However, this behavior does **not work for rotating obstacles**.

For example, the **battery obstacle**:

- If the bot becomes a child of the obstacle
- The rotation transfers to the bot
- This causes unrealistic movement and prevents jumping

To solve this problem:

The **Jump Script** allows parenting to be **enabled or disabled in the Unity Editor**.

This makes two behaviors possible:

| Behavior | Result |
|--------|--------|
| Parenting enabled | Bot moves with platform |
| Parenting disabled | Bot lands on the object and can slide off |

On rotating obstacles there is an object that players can avoid. However, if the AI touches the **knockback object**, it can receive strong knockback forces.

---

# 5. Jump System

The jump system works as follows:

1. The bot walks to a **collider trigger** based on its path.
2. When the bot touches the collider, the jump sequence begins.
3. The bot jumps toward the **target platform selected in the editor**.

Additional parameters control the behavior:

- **Fail chance**  
  Determines if the bot succeeds or fails the jump.

- **Fail percentage**  
  Determines *where in the jump* the failure occurs.

Examples:

| Fail % | Result |
|------|------|
| 100% | Bot almost reaches the platform before falling |
| 0% | Bot fails immediately before jumping |

This parameter is useful for creating both **very short and very long jumps**.

If the AI fails a jump:

- It resets
- It respawns at the **player's current checkpoint**

Because the player's camera is locked, the player never sees the bots respawn.

---

# 6. Respawn System

When a bot falls off the level, it hits a **large collider placed at the bottom of the map**.

This collider triggers the **RespawnCharacter() function**.

The function:

1. Checks the player's current checkpoint
2. Moves the bot to that checkpoint location

This ensures that slower bots **do not fall too far behind the player**.

A bug originally caused bots to keep their velocity after respawning.  
To fix this, the respawn system **resets the bot's velocity to zero**.

---

# 7. BotPathRandomizer Parameters

| Parameter | Default | Description |
|--------|--------|--------|
| minSpeed | 3.5 | Minimum NavMeshAgent speed for this bot |
| maxSpeed | 6 | Maximum NavMeshAgent speed |
| pathOffsetStrength | 1.8 | Maximum sideways offset for random path movement |
| waypointChangeInterval | 1.2s | How often the bot selects a new slight path variation |
| hesitationChance | 0.15 | Chance that the bot pauses briefly |
| hesitationTime | 0.6s | Maximum hesitation duration |

---

# 8. AI Parameters / Tuning

| Parameter | Default | Description |
|--------|--------|--------|
| _jumpDuration | 1.2s | Time to reach the platform |
| _jumpHeight | 1.5 | Maximum jump height |
| _jumpDelay | 0.2s | Delay before the jump starts |
| _useParenting | true/false | Determines whether the bot parents to the platform or uses physics |

---

# 9. Known Issues / Edge Cases

- When two bots collide after both failing a jump, they can respawn with excessive velocity.
- The jump animation can sometimes feel unnatural.
- During a failed jump, gravity is disabled, but the bot can still collide with objects.
- Bots sometimes respawn twice because:
  - The **respawn collider triggers**
  - The **failed jump also triggers a respawn**

---

# 10. Diagrams / Visuals

*(Add diagrams or flowcharts here if needed)*

---

# 11. Implementation Notes

- Scripts are **modular**: `AIPlatformJump` works for both moving and rotating platforms.
- **Rigidbody physics** is only enabled when `_useParenting = false`.
- **Jump coroutines** handle smooth arcs and independent AI movement.
- `BotPathRandomizer` adds variability to speed, path, and hesitation.

---

# 12. References

- Unity NavMesh Documentation  
  https://docs.unity3d.com/Manual/navBuildingNavMesh.html

- Rigidbody / Collider Documentation  
  https://docs.unity3d.com/Manual/PhysicsSection.html
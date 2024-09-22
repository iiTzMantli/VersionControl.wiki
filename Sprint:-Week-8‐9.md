# Playable Character dealing damage and triggering phase function
This past week I struggled with putting a proper behavior tree together and a system where the player was able to deal damage to the boss, in order to see if the phases work. I started off with creating a c++ class for the player and the logic in a diagram format looked like this: 

1. Player Initiates Attack: The player executes an action, like pressing a button to attack.
2. Detect if Boss is Hit: Use collision detection (e.g., line trace or hitboxes) to check if the attack hit the boss.
3. Apply Damage: If the attack hits, apply damage to the boss’s health.
4. Check Boss Health: After applying damage, check the boss’s remaining health.
5. Trigger Phase Change: If the boss's health drops below a certain threshold, activate the next phase. If not, return to normal gameplay.

But there was an issue with unreal and it somehow managed to wipe both my player character code and blueprint for it. I managed to retrieve the c++ back magically but not the blueprint. So instead I used the existing character that spawns using the game mode base of the engine, I couldn't find the c++ file for it, so I went ahead and put it together through its blueprint: 

![VersionControl - Unreal Editor 22_09_2024 8_37_37 PM](https://github.com/user-attachments/assets/8de3ba3f-2fba-44e1-86a6-444f48f729e3)

At first it didn't work, but after getting assistance and feedback it was a minor mistake that I didn't apply to make the blueprint function entirely. After 
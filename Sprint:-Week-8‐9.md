# Playable Character dealing damage and triggering phase function
This past week I struggled with putting a proper behavior tree together and a system where the player was able to deal damage to the boss, in order to see if the phases work. I started off with creating a c++ class for the player and the logic in a diagram format looked like this: 

1. Player Initiates Attack: The player executes an action, like pressing a button to attack.
2. Detect if Boss is Hit: Use collision detection (e.g., line trace or hitboxes) to check if the attack hit the boss.
3. Apply Damage: If the attack hits, apply damage to the boss’s health.
4. Check Boss Health: After applying damage, check the boss’s remaining health.
5. Trigger Phase Change: If the boss's health drops below a certain threshold, activate the next phase. If not, return to normal gameplay.

But there was an issue with unreal and it somehow managed to wipe both my player character code and blueprint for it. I managed to retrieve the c++ back magically but not the blueprint. So instead I used the existing character that spawns using the game mode base of the engine, I couldn't find the c++ file for it, so I went ahead and put it together through its blueprint: 

![VersionControl - Unreal Editor 22_09_2024 8_37_37 PM](https://github.com/user-attachments/assets/8de3ba3f-2fba-44e1-86a6-444f48f729e3)

At first it didn't work, but after getting assistance and feedback it was a minor mistake that I didn't apply to make the blueprint function entirely. The blueprint worked and we were able to deal damage to the boss, but it wasn't taking away the bosses health with the base attack that was applied, so in order for it to work I had to expose my takdamage function in the bosses scripts to unreal by using a macro which looked like this: 

	// This function exposes itself to blueprints to be called out there
	UFUNCTION(BlueprintCallable, Category = "BP_Boss")
	void TriggerPhaseTwo();

Once this was complied I headed to the bosses blueprint to call out the function in there and recomplied it. Everything worked from updating its current health to logging which phase its in and even the bosses size changed to a bigger size: 

![VersionControl - Unreal Editor 22_09_2024 10_20_47 PM](https://github.com/user-attachments/assets/e21025c9-509e-4bee-9dbf-64ee51af76e3)

![VersionControl - Unreal Editor 22_09_2024 10_20_53 PM](https://github.com/user-attachments/assets/b5b85415-7246-43e0-9365-4c1c502b8051)

![VersionControl - Unreal Editor 22_09_2024 10_20_58 PM](https://github.com/user-attachments/assets/dbe4464d-ec44-4f5f-bea9-2920a073457e)

Now that I know my phase system is setup i can move on to the behavior tree knowing that I can simply comeback to add more features and phases to make it entertaining. One thing that I will have to consider is increasing the bosses health in order to make the engagement last longer with the player. Next week I will be focused on developing a behavior tree that will let the boss be flexible with its decsion making based on the order of sequences I have coded into it, in order to act based of the players actions towards them. 
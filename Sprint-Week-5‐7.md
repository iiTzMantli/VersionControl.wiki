# Developing and creating the boss phase for the boss

To develop the phase transitions we have to understand that this feature allows the boss to evolves throughout the encounter, introducing new challenges and keeping players entertained. The way I developed mine was through the bosses health system. Down below I created a flow diagram for it:

Phase Transition Flow Diagram
Flow Diagram Steps:

**Start Phase Transition**

1. Check Current Phase
* If Phase 1, go to Trigger Phase Two
* If Phase 2, go to Trigger Phase Three
* If No further phases, proceed to End

2. Trigger Phase Transition Effects
* Scale Boss
* Update Stats
* Change Attack Patterns

3. Notify Player of Phase Change

4. End

This was simple to setup first we had to setup the phase logic, which includes updating stats, changing the bosses fighitng patterns and making it grow bigger in size by defining a new boolean to track the current phase which is phase one:
//boss phase control
bool bIsPhaseTwo;

To activate this phase transition we would have to trigger it based on how low the bosses health is. I created a code called TriggerPhaseTwo when the bosses health falls under a certain amount of health, which would log this information in Unreal when played:
void ABoss::TriggerPhaseTwo()
{
	if (!bIsPhaseTwo)
	{
		bIsPhaseTwo = true;
		TransitionToPhaseTwo();

		// Log message to say the function was called
		if (GEngine)
		{
			GEngine->AddOnScreenDebugMessage(-1, 5.f, FColor::Green, TEXT("Phase Two Triggered!"));
		}
	}
}

This tells the game to trigger the phases when his health is below 50, which acts as a visual cue to players that the fight is going into a new phase and to be prepared for a real challenge. 

When triggered, the bosses phase two will change the size of the boss, increase their attack power as well as their speed and will be logged to show that the code does work:

void ABoss::TransitionToPhaseTwo()
{
	if (!bIsPhaseTwo)
	{
		bIsPhaseTwo = true;

		//double the size of my boss
		SetActorScale3D(FVector(2.0f));

		//double the stats for the boss
		AttackPower *= 2;
		Speed *= 2;

		if (GEngine)
		{
			GEngine->AddOnScreenDebugMessage(-1, 5.f, FColor::Red, TEXT("Boss has moved to Phase 2!"));
		}
	}
}

The next thing was to turn my c++ code into a blueprint and insert a model that will act as the boss. When I press play the first phase appears with its initial stats showing that it works.
![VersionControl - Unreal Editor 21_09_2024 9_55_39 PM](https://github.com/user-attachments/assets/0cc34211-eb09-4830-bb72-50a5b751e5e1)

This is the  [article](https://medium.com/nerd-for-tech/scripting-a-multi-stage-boss-battle-86fb1c3b984d) that helped me get an idea on how to put together the phases. Just from reading this article and seeing how much the author of this article did, I want to come up with more ideas that I can play around and make my boss a bit more fun and engaging. Such as adding a dashing feature or super jump. 

Health logic
The next thing that I had to work on was how the boss will deal with taking damage in order to be able to see these phases activated when the player damages the boss. It will manage its health and trigger actions all depending on its health threshold. Here is a flow diagram that I put together: 
Boss Damage Handling Flow Diagram
Flow Diagram Steps:

1. Start

2. Check if Boss is Alive
* If No, proceed to End
* If Yes, go to next step

3. Receive Damage from Player

4. Calculate New Health

5. Check if Health is Below Zero
* If Yes, proceed to Trigger Death Sequence
* If No, check if damage threshold is met for phase transition

6. Check if Phase Transition Condition Met
* If Yes, proceed to Trigger Phase Transition
* If No, go to End

7. End

In the header files we defined the variables for health and functions to handle the damage the boss takes:

//Boss stats
float Health;

In the c++ file this is were i created the logic for taking damage and checking the bosses health after damage is applied. This part of the code handles the bosses health by reducing it, logging its current health, if the bosses health is low enough to transition to the second phase and to destroy the boss if there is no health left:

float ABoss::TakeDamage(float DamageAmount, FDamageEvent const& DamageEvent, AController* EventInstigator, AActor* DamageCauser)
{
	// Call the base class implementation
	Super::TakeDamage(DamageAmount, DamageEvent, EventInstigator, DamageCauser);

	// Reduce the boss's health
	Health -= DamageAmount;

	// Log damage and health status to the debug log
	if (GEngine)
	{
		FString HealthMessage = FString::Printf(TEXT("Boss takes %f damage! Current Health: %f"), DamageAmount, Health);
		GEngine->AddOnScreenDebugMessage(-1, 5.f, FColor::Orange, HealthMessage);
	}

	// Check if the boss should transition to Phase 2
	if (Health <= 50.0f && !bIsPhaseTwo)
	{
		TransitionToPhaseTwo();
	}

	// Check if the boss is dead
	if (Health <= 0.0f)
	{
		// Log death
		if (GEngine)
		{
			GEngine->AddOnScreenDebugMessage(-1, 5.f, FColor::Red, TEXT("Boss has been defeated!"));
		}

		// Call death function or destroy the boss
		Destroy();
	}

	return DamageAmount;  // Return the amount of damage taken
}

This function makes sure that every time the boss takes damage its health is reduced accordingly. 

The next thing that I had to put together was having a playable character that would be able to deal damage to the boss. I wanted to make sure this was only reliant on coding and I thought about using the existing template character to deal damage to the boss to make the process easier. At first I struggled to find the c++ file for this character and decided to research for ways on the internet to make this character deal damage to the boss using the character in the template.
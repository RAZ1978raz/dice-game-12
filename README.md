# dice-game-12
import random

wins = 0
losses = 0

print("Welcome to Dice Game 12!")
print("Roll all 3 dice and try to get exactly 12 points.")
print("More than 12 = lose, less than 12 = try again next round.")

while True:
    dice = [0, 0, 0]
    rolled = []
    
    print("\n--- NEW ROUND ---")
    
    while len(rolled) < 3:
        print(f"\nDice: {dice[0]} {dice[1]} {dice[2]} | Total: {sum(dice)}")
        print(f"Wins: {wins} | Losses: {losses}")
        
        choice = input("Roll which die? (1, 2, 3) or 'q' to quit: ").strip()
        
        if choice == 'q':
            print(f"\nFinal Score - Wins: {wins}, Losses: {losses}")
            print("Thanks for playing!")
            exit()
        
        if choice not in ['1', '2', '3']:
            print("Please enter 1, 2, 3, or q")
            continue
        
        die_number = int(choice)
        
        if die_number in rolled:
            print(f"You already rolled die #{die_number}! Pick another one.")
            continue
        
        roll = random.randint(1, 6)
        dice[die_number - 1] = roll
        rolled.append(die_number)
        print(f"Die #{die_number} rolled: {roll}")
    
    total = sum(dice)
    print(f"\nRound over! Dice: {dice[0]} + {dice[1]} + {dice[2]} = {total}")
    
    if total == 12:
        wins += 1
        print("🎉 PERFECT! YOU WIN! 🎉")
    elif total > 12:
        losses += 1
        print("💥 BUST! Too high - you lose.")
    else:
        print("Not quite 12 - no win or loss this round.")
    
    print(f"Wins: {wins} | Losses: {losses}")

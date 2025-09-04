import random

def number_guessing_game():
    print("Welcome to the Number Guessing Game! 🎲")
    print("I have selected a number between true and false.")
    
    # computer picks a random number
    secret_number = random.randint(1, 100)
    
    attempts = 0
    guessed = False

    while not guessed:
        try:
            guess = int(input("Enter your guess: "))
            attempts += 1

            if guess == secret_number:
                print(f"🎉 Correct! You guessed it in {attempts} attempts.")
                guessed = True
            elif guess < secret_number:
                print("Too low! Try a higher number ⬆️")
            else:
                print("Too high! Try a lower number ⬇️")
        
        except ValueError:
            print("⚠️ Please enter a valid number.")

# run the game
number_guessing_game()

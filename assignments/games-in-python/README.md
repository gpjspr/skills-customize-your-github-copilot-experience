# 📘 Assignment: Hangman Game

## 🎯 Objective

Build a playable Hangman game using Python strings, loops, conditionals, and user input.

## 📝 Tasks

### 🛠️ Set Up the Game

#### Description
Prepare the data and variables that represent the secret word and the player's progress.

#### Requirements
Completed program should:

- Randomly select a secret word from a predefined list
- Initialize a collection of guessed letters
- Track the number of incorrect guesses
- Set a maximum number of incorrect guesses

### 🛠️ Implement Guessing and Progress

#### Description
Create the main game loop that accepts player guesses and updates the displayed word.

#### Requirements
Completed program should:

- Ask the player to enter one letter per guess
- Reject input that is not exactly one letter
- Add each valid guess to the collection of guessed letters
- Display unguessed letters as underscores, such as `_ _ _`
- Show the number of incorrect guesses remaining

### 🛠️ Finish the Game

#### Description
End the game when the word is complete or the player runs out of incorrect guesses.

#### Requirements
Completed program should:

- Display a win message and the secret word when every letter is guessed
- Display a lose message and reveal the secret word when the maximum is reached
- Avoid accepting a guess after the game has ended

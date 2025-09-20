# Treasure Island Game Code Explanation

## 1️⃣ Printing the Welcome ASCII Art
print("""...""")
- This part prints a large decorative drawing of the island and treasure.
- Purpose: to make the game visually attractive at the start.

---

## 2️⃣ Displaying the Starting Message
print("Welcome to my island!\nThere are two doors in front of you.🚪 a red door and 🚪 a blue door")
- Shows the player the start of the story and presents two doors to choose from.

---

## 3️⃣ Getting the Door Choice
choose = input("which door do you want to open?\n").lower()
- The player types red or blue.
- .lower() converts the input to lowercase so it works even if the player types RED, Red, or rEd.

---

## 4️⃣ Branching Based on Door Choice (if / elif / else)
- *If blue is chosen:*
print("Oops! You chose the crocodile door. Game over! 🐊🐊🐊")
Result: Loss, because the blue door has crocodiles.

- *If red is chosen:*
print("Great! now you entered a room. You found three boxes: White, Black, Green")
Result: Enter a room with three boxes.

- *Any other input:*
print("Invalid choice! ✖️🤷‍♂️")
Result: Invalid choice message.

---

## 5️⃣ Getting the Box Choice
box = input("Which box do you open?\n").lower()
- The player chooses between white, black, or green.

---

## 6️⃣ Branching Based on Box Choice
- *white:*  
print("Oops! You opened a box filled with snakes 🐍🐍🐍")
Result: Loss.

- *black:*  
print("Oops! You opened a box filled with spiders 🕷🕷🕷")
Result: Loss.

- *green:*  
print("Congratulations! You found the treasure! 💰💰💰")
Result: Win.

- *Any other input:*  
print("Invalid choice! ✖️🤷‍♂️")
Result: Invalid input message.

---

## ✅ Summary
- The game has *two sequential choices*:
  1. Door (red or blue)  
  2. Box (white, black, green)  

- Choosing the correct path leads to *winning the treasure*.  
- Any wrong choice results in *losing the game*.
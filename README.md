# 💗 Mitsuri Kanroji Typing Test Game

A fun and interactive typing test webpage inspired by **Mitsuri Kanroji**, the Love Hashira from the popular anime Demon Slayer. This project allows users to practice their typing skills by typing a motivational paragraph and checking their accuracy through color-coded results.

---

## 📌 1. Project Overview

The Mitsuri Kanroji Typing Test is a simple frontend project developed using HTML, Tailwind CSS, CSS, and JavaScript.

The main purpose of this project is to create an attractive typing practice interface where users can compare their typed text with an original paragraph.

The webpage uses a pink, purple, and white color combination to match Mitsuri Kanroji's theme.

## 🎨 2. Design and UI Structure

The webpage contains the following sections:

### 1. Header Section
- Displays the Demon Slayer title.
- Contains the main heading "Typing Test".
- Shows a subtitle encouraging users to practice typing.
- Uses pink text highlights for an attractive appearance.

### 2. Typing Challenge Card
- Displays the main typing challenge inside a white rounded card.
- Uses a light pink background for the paragraph container.
- Shows the motivational paragraph that users need to type.
- Uses rounded corners and shadow effects.

### 3. Text Input Section
- Provides an input field where users can type the given paragraph.
- Includes a placeholder message.
- Uses a pink border and focus effect.

### 4. Check Results Button
- A full-width pink button.
- Uses a hover effect and smooth transition.
- Calls the JavaScript `checkTyping()` function when clicked.

### 5. Footer Section
- Displays a small message dedicated to Mitsuri Kanroji.
- Maintains the anime-inspired theme.

---

## 🛠️ 3. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Creates the webpage structure. |
| CSS3 | Adds custom styling and background images. |
| Tailwind CSS | Provides utility classes for layout, spacing, colors, and responsiveness. |
| JavaScript | Implements the typing comparison functionality. |
| Google Fonts | Uses the Poppins font family. |

---

## ⚙️ 4. JavaScript Functionality

JavaScript is used to compare the original paragraph with the text entered by the user.

The entire functionality is controlled by one function:

`checkTyping()`

### Step 1: Get the Original Paragraph

```javascript
let original = document.getElementById("paragraph").innerText;
```

- `document.getElementById()` selects the HTML element with the ID `paragraph`.
- `innerText` retrieves the visible text from that element.
- The original paragraph is stored inside the `original` variable.

### Step 2: Get the User's Typed Text

```javascript
let typed = document.getElementById("type").value;
```

- Selects the input field using its ID `type`.
- `.value` retrieves the text entered by the user.
- The entered text is stored inside the `typed` variable.

### Step 3: Create an Empty Result Variable

```javascript
let result = "";
```

- Creates an empty string.
- This variable stores the final HTML output.
- Correct, incorrect, and remaining characters are added to it.

### Step 4: Use a For Loop

```javascript
for (let i = 0; i < original.length; i++) {
```

- The `for` loop starts from index `0`.
- `original.length` gives the total number of characters in the original paragraph.
- The loop checks every character one by one.
- `i++` increases the index after each iteration.

### Step 5: Check the Typed Text Length

```javascript
if (i < typed.length) {
```

This condition checks whether the user has entered a character at the current index.

If a character exists, JavaScript compares it with the original character.

### Step 6: Compare Individual Characters

```javascript
if (original.charAt(i) == typed.charAt(i)) {
```

- `charAt(i)` returns the character at a particular index.
- JavaScript compares the original character with the typed character.
- If both characters match, the character is considered correct.

### Step 7: Highlight Correct Characters

```javascript
result += "<span class='text-green-600'>" + original.charAt(i) + "</span>";
```

- Adds the correct character to the result variable.
- Tailwind CSS class `text-green-600` makes the character green.
- The `+=` operator adds new content to the existing result.

### Step 8: Highlight Incorrect Characters

```javascript
else {
    result += "<span class='text-red-600'>" + original.charAt(i) + "</span>";
}
```

- If the typed character does not match the original character, the `else` block executes.
- The incorrect character is highlighted in red.
- The original paragraph's character is displayed in the result.

### Step 9: Display Remaining Characters

```javascript
else {
    result += "<span class='text-gray-800'>" + original.charAt(i) + "</span>";
}
```

This condition executes when the user has not typed enough characters to reach the current index.

- Remaining characters are displayed in their original dark gray color.
- This helps users identify how much of the paragraph is still incomplete.

### Step 10: Update the Paragraph

```javascript
document.getElementById("paragraph").innerHTML = result;
```

- Selects the original paragraph element.
- `innerHTML` replaces its existing content with the generated HTML.
- Displays green, red, and gray characters according to the comparison results.

---

## 🧠 5. Complete JavaScript Logic Flow

The complete working process follows this sequence:

1. User opens the typing test webpage.
2. The original paragraph appears on the screen.
3. User types the paragraph inside the input field.
4. User clicks the Check Results button.
5. The `checkTyping()` function executes.
6. JavaScript retrieves the original paragraph and typed text.
7. A `for` loop checks every character.
8. An `if-else` condition compares both characters.
9. Correct characters become green.
10. Incorrect characters become red.
11. Untyped characters remain gray.
12. The `innerHTML` property updates the paragraph with the results.

---

## 📚 6. JavaScript Concepts Practiced

This project demonstrates the following JavaScript concepts:

- Variables (`let`)
- Functions
- DOM Manipulation
- `document.getElementById()`
- `.innerText`
- `.value`
- `.innerHTML`
- `for` loop
- `if-else` conditions
- String `.length` property
- `charAt()` string method
- String concatenation (`+=`)
- Button `onclick` event

---

## 📱 7. Responsive Design

The webpage uses Tailwind CSS responsive utility classes to adjust the layout for different screen sizes.

- `max-w-5xl` controls the maximum content width.
- `mx-auto` centers the main container.
- `px-5` provides horizontal spacing.
- `md:text-6xl` increases the heading size on medium and larger screens.
- `p-6 md:p-8` adjusts card padding according to screen size.

---

## 🚀 8. Project Purpose

This project is created for frontend development practice. It helps beginners understand how HTML, CSS, Tailwind CSS, and JavaScript work together to create an interactive webpage.

It is especially useful for learning loops, conditional statements, string comparison, DOM manipulation, and dynamic HTML updates.

---

## 👨‍💻 9. Developer Notes

**Project Name:** Mitsuri Kanroji Typing Test

**Project Type:** Frontend Web Development

**Main Languages:** HTML, CSS, JavaScript

**CSS Framework:** Tailwind CSS

**Theme:** Demon Slayer – Mitsuri Kanroji

**Main JavaScript Function:** `checkTyping()`

**Difficulty Level:** Beginner

---

### 💗 Final Note

This project combines a beautiful anime-inspired design with basic JavaScript programming logic. It is a beginner-friendly project that demonstrates how simple JavaScript concepts can be used to build interactive and visually attractive web applications.

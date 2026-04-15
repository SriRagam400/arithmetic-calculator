# Basic Arithmetic Calculator

A simple, browser-based arithmetic calculator built with **HTML**, **CSS**, and **JavaScript** as part of the CA 1.3 assessment task.

---

## Features

- Enter **two numbers** using clearly labelled input fields
- Perform **four arithmetic operations**: Add, Subtract, Multiply, Divide
- View the **result** displayed in a dedicated result section
- **Input validation** with clear error messages for missing or invalid values
- **Division-by-zero** protection with a descriptive error message
- A **Clear** button to reset all fields and start again

---

## Files

| File | Description |
|------|-------------|
| `calculator.html` | The complete calculator — HTML, CSS, and JavaScript in one file |
| `README.md` | This documentation file |

---

## How It Was Built

### Step 1 — HTML Structure

Two `<input type="number">` fields capture the user's numbers. Four `<button>` elements trigger each operation via `onclick`. A `<div>` displays the result and small `<div>` elements show validation errors beneath each input.

### Step 2 — CSS Styling

CSS is written inside a `<style>` block in the `<head>`. Includes a dark background, glassmorphism card, colour-coded buttons, focus states on inputs, red error states, and a purple result colour on success.

### Step 3 — JavaScript Logic

Three functions handle the calculator:

- **`validateInput()`** — checks if a field is empty or not a valid number
- **`calculate()`** — validates both inputs then uses a `switch` statement to perform the correct operation and display the result
- **`clearAll()`** — resets all inputs, errors, and the result display

### Step 4 — Data Validation

| Scenario | Error Shown |
|---|---|
| Field is empty | "This field is required." |
| Input is not a number | "Please enter a valid number." |
| Dividing by zero | "Cannot divide by zero." |

---

## How to Run

1. Download `calculator.html`
2. Open it in any web browser
3. No installation needed

---

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and inputs |
| CSS3 | Styling and layout |
| JavaScript | Logic and validation |
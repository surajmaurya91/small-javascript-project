# DOM Event Listener Project

This is a small JavaScript project that demonstrates how to use DOM event listeners to create interactive hover effects on HTML elements.

## What this project does

The page contains four square boxes arranged in a simple layout. When the user hovers over each box:

- The first square changes color and displays a random number.
- The second square changes color on hover.
- The third square changes to a random RGB color.
- The fourth square changes the colors of the other squares at the same time.

## Technologies used

- HTML
- CSS
- JavaScript

## Project structure

- index.html - Contains the layout of the page
- style.css - Adds styling for the boxes and page layout
- script.js - Handles all mouseenter and mouseleave events

## How it works

The JavaScript file selects each square using `document.getElementById()` and attaches event listeners such as:

- `mouseenter`
- `mouseleave`

These events change the background color and content of the squares dynamically.

## How to run

1. Open the project folder in your browser.
2. Launch `index.html`.
3. Hover over the boxes to see the effects.

## Learning purpose

This project is a beginner-friendly example of:

- DOM selection
- Event handling
- Dynamic style changes
- Random number and color generation

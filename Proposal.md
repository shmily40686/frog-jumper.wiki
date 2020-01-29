``# JS Project Proposal: Frog Jumper

### Background

This will be a game that may seem like a combination of the Google dino jumping game and Frogger. My idea is to have random obstacles coming from one side of the screen to the other. The frog will be able to jump to avoid the obstacles. A player will earn a score relative to how long they survive without hitting an object.

### Functionality & MVP

Frog Jumper will be able to:
 * Start a game and reset after dying
 * Player input with spacebar will make the frog jump
 * Random obstacles will be created and move across screen

In addition, this project will include:
 * An About modal describing the game and how to play
 * A production README

Frog Jumper will have only one screen. There will be links for my profiles at the bottom of the page and the about link will be in the top corner. The frog will be in the bottom left of the screen and objects will come from one side to the other.

### Architecture and Technologies

This project will be implemented with the following technologies:
 * JavaScript for game logic
 * HTML5 canvas for rendering game
 * Webpack to bundle files

### Implementation Timeline

Day 1: Setup all necessary dependencies, including getting webpack up and running and creating the canvas. Write a basic entry file to the JS files. Learn the basics of canvas. Goals for the day:
 * Create a bundle with Webpack
 * Learn enough canvas to create multiple instances of something

Day 2: Dedicate this day to learning the canvas API. Build out the obstacle objects. Create logic to move them from right side to left side. Create the frog using canvas. Goals for the day:
 * Create obstacles using canvas and control their movement
 * Create frog object

Day 3: Add logic to detect collisions. Allow frog to move depending on user input. Add Github, LinkedIn, and About links. Populate About modal. Add logic for score and hi score. Add Retry logic. Goals for the day:
 * End game when frog hits object
 * Move frog when player hits spacebar
 * Increment score as time continues
 * Make obstacles and frog look better (css or image)
 * Use appropriate fonts for text
 * Add logos for LinkedIn and Github

### Bonus features

Possible extras:
 * Increase speed of objects as time goes on
 * Implement night-mode
 * Increase frequency of obstacles as time increases

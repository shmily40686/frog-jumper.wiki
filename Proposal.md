# JS Project Proposal: Frog Jumper

### Background

This will be a game that may seem like a combination of the Google dino jumping game and Frogger. My idea is to have random obstacles (alligators, logs, etc) coming from one side of the screen to the other. The frog will be able to move around to avoid the obstacles which are randomly created. A player will earn a score relative to how long they survive without hitting ab object.

### Functionality & MVP

Frog Jumper will be able to:
 * Start a game and reset after dying
 * Player input with arrow keys will move the frog
 * Random obstacles will be created and move across screen

In addition, this project will include:
 * An About modal describing the game and how to play
 * A production README

Wireframes

______________________________________________________________________
|                                                                About
|
| Obstacles                      Frog                          Obstacles
|   end                          over                            start
|  here                          here                            here
|
|
| LinkedIn
|_Github________________________________________________________________

Frog Jumper will have only one screen. There will be links for my profiles at the bottom of the page and the about link will be in the top corner. The frog will be in the middle of the screen and objects will come from one side to the other.

### Architecture and Technologies

This project will be implemented with the following technologies:
 * JavaScript for game logic,
 * D3.js with HTML5 for effects rendering,
 * Webpack to bundle files

### Implementation Timeline

Day 1: Setup all necessary Node modules, including getting webpack up and running and D3.js installed. Write a basic entry file and include the D3 library. Learn the basics of D3.js. Goals for the day:
 * Create a bundle with Webpack
 * Learn enough D3.js to create multiple instances of an element.

Day 2: Dedicate this day to learning the D3.js API. Build out the Obstacle objects. Create logic to move them from right side to left side. Create the frog using D3.js. Goals for the day:
 * Create obstacles using D3 and control their movement
 * Create frog object

Day 3: Add logic to detect collisions. Allow frog to move depending on user input. Add Github, LinkedIn, and About links. Populate About modal. Add logic for score and hi score. Add Retry logic. Goals for the day:
 * End game when frog hits object.
 * Move frog when players hits a key.
 * Increment score using setInterval
Day 4: Improve styling. Goals for the day:
 * Make obstacles and frog look better (css or image).
 * Use appropriate fonts for text.
 * Add logos for LinkedIn and Github

### Bonus features

Possible extras:
 * Increase speed of objects as time goes on.
 * Implement night-mode.
 * Increase frequency of obstacles as time increases.

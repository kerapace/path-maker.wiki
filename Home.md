# Path-Maker

Hello! Welcome to the Path-Maker wiki! Path-Maker is a tool I coded in June 2021 to help myself out in a tabletop game I was playing.

## Motivation

In early 2021, I was playing in a game of OD&D run by a friend of mine. He was a real grognard, and insisted on running the game as close as possible to the original rules-as-written. This meant that there were a lot of unconventional decisions made-- all player discussion was treated as in-character, carrying capacity limits were strictly enforced, and last but not least, the party had to create their own map, entirely from scratch. After a couple sessions, it fell to me to survey the dungeon, and so I went looking for a lightweight JavaScript app that would make it simple to accomplish mapping in this way-- but nothing I found had all the functionality I needed, so I decided to write my own.

## Features

What I'm aiming for at first is to make a basic graph paper app, with the ability to draw shapes (lines, arcs and freehand drawings), that supports snapping to grid and arbitrary amounts of panning. This will probably take a day or two. After that, I want to make sure I can save the state of the page and allow users to export it as an image or as a serialized JSON object. After that, I want to introduce tokens and waypoints and allow distance calculations using the classic D&D "one move is 5ft" norm. If I have additional time I may consider adding a basic dice-roller and combat calculator.

## Frameworks and Architecture

I'm going to be rendering most of the graphics in my application using SVG elements, so I'm going to be using GSAP to let me animate elements that are in the process of being constructed, while using JavaScript/HTML5 to instantiate and use a canvas element, as well as to save and persist in localStorage the elements that have been rendered. Depending on how much time I have, I may or may not look into additional views with something like WebGL as well.


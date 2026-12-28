# How Does VECTOR Turn?

An interactive explorable about VECTOR, a battle bot I built (4 wheels, ESP32, wedge). It explains how a bot with no steering wheel turns, then lets you play with it.

Made for the Hack Club Explorables Challenge.

## What's inside
1. **Write-up** with photos of the real bot and diagrams: same speed = straight, different speed = curve, opposite = spin.
2. **Turning simulator** with left/right wheel trails, a turning circle, speed arrows and adjustable trail length.
3. **Wheel size and speed** (speed = RPM x pi x diameter).
4. **Battery and motor voltage** (3 cells, driver drop, PWM).
5. **Obstacle course** with 3 gates, walls, a bump penalty and a best score saved in your browser (localStorage).

## Built with
Plain HTML, CSS and JavaScript (canvas). No libraries, no frameworks, no backend, nothing to install.

## How to run
Open `index.html` in a web browser. Online version: (https://github.com/Chidera12-tech/vector-explorable.git)

## Credits and notes
- Photos are real photos of my bot (frames from my own videos). The bot, arena and diagrams are drawn in code. No AI-generated images, art or audio.
- Code was written with help from Claude (an AI assistant), then tested and edited by me.
- The structure (question, input, math, picture) comes from the Hack Club Explorables tutorial.
- Bot sizes, motor speed and voltage rating are estimates. They can be changed at the top of the script in `index.html`.

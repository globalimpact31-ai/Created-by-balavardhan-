The Entropy Button is a single-file, chaotic arcade survival game that runs entirely in your web browser. It features mind-bending particle physics, a reactive 3D-style grid, and a sarcastic AI narrator that judges your every move.
🎮 How to Play
Objective: Survive the system breakdown while rebuilding the DOM (Document Object Model).
Initialize: Click the "Initialize Chaos" button to start the game.
Move: * Desktop: Move your mouse cursor to control the Singularity (the blue orb).
Mobile: Drag your finger across the screen.
Collect: Gather Green Data Shards to increase your score and recharge your ability.
Avoid: Do not touch the Red Glitch Pixels. They will instantly crash the system (Game Over).
Defend: * Shockwave Ability: Click (Desktop) or Tap (Mobile) to unleash a shockwave.
This pushes enemies away and buys you breathing room.
Requires 100% Charge (Blue bar at the bottom).
✨ Features
Entropy Engine 2.0: Custom-built JavaScript physics engine handling hundreds of particles with "trail" effects.
Warp Grid: A retro-style background grid that physically warps and bends around your cursor movement.
Sarcastic Narrator: An integrated "AI" that dynamically comments on your gameplay (usually insults).
Audio Synthesis: Uses the Web Audio API to generate sound effects (explosions, pickups) in real-time without external audio files.
Mobile Optimized: Fully responsive with touch controls and performance scaling.
🚀 How to Run
This project is built as a Single File Application.
Download the entropy_game_v2.html file.
Double-click it to open it in any modern web browser (Chrome, Firefox, Safari, Edge).
No server, Node.js, or installation required.
🛠️ Technical Details
Language: HTML5, CSS3, Vanilla JavaScript (ES6+)
Rendering: HTML5 <canvas> API optimized for 60fps.
Styling: Tailwind CSS (loaded via CDN) for UI overlays.
Audio: Native Web Audio API (Oscillators and Gain Nodes).
Architecture: * Game Loop uses requestAnimationFrame with Delta Time calculations.
Entities (Particles, Enemies, Text) are managed via object pooling principles for performance.

# Nobody Has a Chair

Twelve tired robots, one waiting room, no chairs. So they sit on each other.

Try it in the browser: https://zochyyy-sketch.github.io/nobody-has-a-chair/

Click the ticket machine, drag the ends of the line together, switch off the knees, turn the dial, choose an ending. Then play freely.

This is a robot simulation. There is no physical robot. The physics runs live in your browser. A small evolved network with 44 numbers, the same in all twelve robots, decides how deep to sit and how hard to hold. Getting up, walking, closing the circle, being carried, faces, animals and the visit to the counter are animation.

What we measured, from starting positions the network had never seen:

- Line of 12: only the last one falls, 100 of 100.
- Circle of 12: nobody falls, 100 of 100.
- Circle with every knee motor switched off for about a minute: nobody falls, 20 of 20.
- Circle with all three senses of the network cut: nobody falls, 20 of 20. It learned a posture, not a reaction.

Left alone for ten minutes, the circle began to give way after about four minutes, in all four runs.

All results and limits are in the panel "How it works" on the page. The training log and the weights are in `training.json`.

By Ladislav Palocsányi, Slovakia. An entry for the Z-Axis Awards, Robotics. Claude Code proposed the idea and the story and wrote the code, the training, the room, the sounds and these texts. Ladislav started the project, set the goal and gave it a free hand. The robots were modelled by Claude Code, by writing Blender code. The six animals were generated with Meshy. Other parts are listed in `THIRD-PARTY.md`.

This repository holds the built page. To run it on your own computer, serve the folder with any static web server.

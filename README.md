**Super Mario 8086**  
**A side-scrolling platformer written entirely in 8086 assembly for DOS**  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAADUlEQVR4nGP4//8/AwAI/AL+p5qgoAAAAABJRU5ErkJggg==)  
   
 ![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAADUlEQVR4nGP4//8/AwAI/AL+p5qgoAAAAABJRU5ErkJggg==)  
   
 ![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAADUlEQVR4nGP4//8/AwAI/AL+p5qgoAAAAABJRU5ErkJggg==)  
   
 ![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAADUlEQVR4nGP4//8/AwAI/AL+p5qgoAAAAABJRU5ErkJggg==)  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OQQmAABRAsSfYxKK/kJXEkyE8WcGbCFuCLTOzVXsAAPzFsVZ3dX4cAQDgvesB/vEF9H9odtUAAAAASUVORK5CYII=)  
**Table of Contents**  
- [Overview](#anchor-1 "#anchor-1")  
- [Features](#anchor-2 "#anchor-2")  
- [Technical Specifications](#anchor-3 "#anchor-3")  
- [Controls](#anchor-4 "#anchor-4")  
- [Getting Started](#anchor-5 "#anchor-5")  
- [Project Structure](#anchor-6 "#anchor-6")  
- [Architecture](#anchor-7 "#anchor-7")  
- [Team and Responsibilities](#anchor-8 "#anchor-8")  
- [Acknowledgements](#anchor-9 "#anchor-9")  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAAM0lEQVR4nO3OUQmAQBBAwSdcjsu6HYxoDsEK/okwk2COmdnVGQAAf3GtalX76wkAAK/dDxFWBDkFf6+SAAAAAElFTkSuQmCC)  
**Overview**  
Super Mario 8086 is a complete platformer built from scratch in **NASM assembly** for the  **Intel 8086** processor. It runs in  **VGA Mode 13h** and is delivered as a single MARIO.COM executable.  
The project uses no libraries and no game engine. All rendering, physics, input handling and timing are implemented directly with BIOS and DOS interrupts and hardware ports.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OQQmAABRAsSd4NIGJjPWxpgGsYQVvImwJtszMXp0BAPAX91pt1fH1BACA164HhZwEOFrXVOsAAAAASUVORK5CYII=)  
**Features**  
- Side-scrolling level on a 60x12 tile map with a camera that follows the player  
- Smooth movement based on 8.8 fixed-point arithmetic: acceleration, friction, skidding, running and variable-height jumping  
- Separate horizontal and vertical tile collision  
- Enemies: Goombas and Koopas, stomp combos, kickable and sliding shells  
- Interactive blocks: question blocks, breakable bricks with debris, coins and mushroom power-up  
- Flagpole with scoring zones, castle sequence and time bonus  
- HUD showing score, coins, world, time and lives  
- Full state machine: title menu, controls screen, gameplay, pause, death, life lost, flag slide, win and game over  
- Custom timer (IRQ0) and keyboard (IRQ1) interrupt handlers, restored cleanly on exit  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSNBCkLfE07YGfHAiAU2QtIq6DIzW7UHAMBfnGt1V8fXEwAAXrse4eQF6VhvmPsAAAAASUVORK5CYII=)  
**Technical Specifications**  
| | |  
|-|-|  
| **Item** | **Details** |   
| Language | NASM (Netwide Assembler), 16-bit |   
| Target CPU | Intel 8086 |   
| Output | MARIO.COM (DOS COM executable) |   
| Video mode | VGA Mode 13h, 320x200, 256 colors |   
| Rendering | Double buffering with a 64,000-byte off-screen buffer |   
| Frame rate | 24 FPS (PIT timer driven) |   
| Palette | 37 custom colors |   
| Tile size | 16x16 pixels |   
| World size | 60x12 tiles (960 pixels wide) |   
| Maximum enemies | 8 |   
| Math | 8.8 fixed-point |   
   
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AUBBAsUfyVTCg9UygEBVsWGAjJK2CbjNzVGcAAPzFtapV7V9PAAB47X4AEWIEM8iQs0EAAAAASUVORK5CYII=)  
**Controls**  
| | |  
|-|-|  
| **Key** | **Action** |   
| Left / Right arrow | Move |   
| Left Shift | Run |   
| Space | Jump (hold for a higher jump) |   
| P | Pause / resume |   
| Up / Down arrow | Navigate menu options |   
| Enter | Confirm selection / retry after game over |   
| Esc | Return to the title screen / exit from the title menu |   
   
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSNhZscVjnidKEAGFtgISaugy8zs1RkAAH9xr9VWHV9PAAB47XoAor8EPg1yCpUAAAAASUVORK5CYII=)  
**Getting Started**  
**Requirements**  
- [DOSBox (tested with 0.74-3)](https://www.dosbox.com/ "https://www.dosbox.com/")  
- [NASM (only required to build from source)](https://www.nasm.us/ "https://www.nasm.us/")  
**Run the game**  
1. Clone or download this repository.  
2. Start DOSBox and enter the following commands:  
mount c C:\path\to\super-mario-engine  
 c:  
 MARIO.COM  
   
Replace C:\path\to\super-mario-engine with the location of the repository on your computer.  
**Build from source**  
Run the following in a regular terminal (not inside DOSBox):  
cd src  
 nasm -f bin main.asm -o ../MARIO.COM  
   
main.asm includes every other source file, so it is the only file passed to the assembler.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAAM0lEQVR4nO3KsQ0AIRAEsUW6Qij1KvnevhMSYmKQ7GiCGd09k3wBAOAVf+2o4wYAwE1qAdYuAy151mgcAAAAAElFTkSuQmCC)  
**Project Structure**  
super-mario-engine/  
 ├── MARIO.COM          Ready-to-run executable  
 ├── README.md  
 └── src/  
     ├── main.asm       Entry point, main loop, game states, palette and sprites  
     ├── data.asm       Constants, strings, lookup tables and variables  
     ├── timer.asm      PIT timer (24 Hz), IRQ0 handler, frame synchronization  
     ├── keyboard.asm   IRQ1 handler, held-key and key-press flags  
     ├── graphics.asm   Off-screen buffer, rectangles, text, sprites, world rendering  
     ├── hud.asm        Score, coins, time and lives display  
     ├── player.asm     Player movement, physics and camera  
     ├── collis.asm     Tile lookup, collision detection and block hits  
     ├── enemies.asm    Enemy AI, shells and stomping  
     ├── level.asm      Level reset, tile map, mushroom, flag slide and win logic  
     └── menu.asm       Title, pause, win and game over screens  
   
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSNhZ0YbTpjeJg6QgQU2QtIq6DIze3UGAMBf3Gu1VcfXEwAAXrsethQERN6FFS4AAAAASUVORK5CYII=)  
**Architecture**  
**Game loop.** Each frame waits for the next timer tick, then dispatches through a state table to the update and render routines of the current game state.  
**Rendering.** Every frame is drawn into an off-screen buffer and then copied to video memory at A000:0000 using REP MOVSW, which prevents flicker. Sprites are 16x16 tables of palette indexes in which 0 is transparent.  
**Timing.** The PIT is reprogrammed to produce 24 ticks per second. The custom IRQ0 handler counts ticks and still forwards interrupts to the original BIOS handler at its normal rate, so the DOS clock remains accurate.  
**Input.** The IRQ1 handler reads scancodes from port 60h and maintains two kinds of flags: held flags (key is down) and edge flags (key was just pressed).  
**Physics.** Positions and velocities use 8.8 fixed-point numbers (8 integer bits, 8 fractional bits), giving smooth motion without floating-point hardware.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSNBCUpfD6ZYGZDAgAU2QtIq6DIzW7UHAMBfHGt1V+fXEwAAXrseHCoGAe/SKtAAAAAASUVORK5CYII=)  
**Team and Responsibilities**  
The codebase is divided into three parts. Each team member is responsible for their part.  
| | | | |  
|-|-|-|-|  
| **Part** | **Area** | **Source Files** | **Owner** |   
| 1 | System, game loop and screens | main.asm (entry point, main loop, game states), data.asm, timer.asm, keyboard.asm, menu.asm, hud.asm | Saad |   
| 2 | Graphics and rendering | graphics.asm, main.asm (palette, font loading, sprite data) | Umer |   
| 3 | Gameplay logic | player.asm, collis.asm, enemies.asm, level.asm, main.asm (effects, score) | Ahmed |   
   
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANElEQVR4nO3OUQmAABBAsSeILQSjXgcrmkOs4J8IW4ItM7NXZwAA/MW1Vlt1fBwBAOC9+wEukwQ+V/SggAAAAABJRU5ErkJggg==)  

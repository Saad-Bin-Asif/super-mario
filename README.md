<h1 align="center">🍄 Super Mario 8086</h1>

<p align="center">
  <b>A side-scrolling platformer written entirely in 8086 assembly for DOS</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/language-NASM%20Assembly-1f6feb?style=for-the-badge" alt="NASM" />
  <img src="https://img.shields.io/badge/CPU-Intel%208086-e5534b?style=for-the-badge" alt="8086" />
  <img src="https://img.shields.io/badge/platform-DOS-2ea043?style=for-the-badge" alt="DOS" />
  <img src="https://img.shields.io/badge/video-VGA%20Mode%2013h-f0883e?style=for-the-badge" alt="VGA" />
</p>

---

## 🎮 About

A complete Super Mario style game built from scratch in NASM assembly. It runs in VGA Mode 13h as a single `MARIO.COM` file, with no libraries and no engine: rendering, physics, input and timing all use BIOS/DOS interrupts and hardware ports directly.

## ✨ Features

- 🧱 Side-scrolling 60x12 tile level with a following camera
- 🏃 Smooth 8.8 fixed-point physics: running, skidding and variable-height jumps
- 👾 Goombas, Koopas and sliding shells with stomp combos
- ❓ Question blocks, breakable bricks, coins and mushroom power-up
- 🚩 Flagpole scoring, castle walk and time bonus
- ⏱️ Custom timer (IRQ0) and keyboard (IRQ1) interrupt handlers

## 🧠 Tech

| | |
| --- | --- |
| 💻 **CPU** | Intel 8086 (16-bit) |
| 🖥️ **Video** | VGA Mode 13h, 320x200, 256 colors |
| 🎞️ **Rendering** | Double buffering, 24 FPS |
| 📦 **Output** | `MARIO.COM` (DOS COM file) |

## 🕹️ Controls

| Key | Action |
| --- | --- |
| ⬅️ ➡️ | Move |
| `Left Shift` | Run |
| `Space` | Jump (hold for higher) |
| `P` | Pause / resume |
| ⬆️ ⬇️ | Menu navigation |
| `Enter` | Confirm / retry |
| `Esc` | Back to title / exit |

## 🚀 Run and Build

> [!TIP]
> Run the game in [DOSBox](https://www.dosbox.com/):

```
mount c C:\path\to\super-mario-engine
c:
MARIO.COM
```

> [!NOTE]
> To build from source, install [NASM](https://www.nasm.us/) and run in a normal terminal:

```sh
cd src
nasm -f bin main.asm -o ../MARIO.COM
```

## 👥 Team

| Part | Area | Files | Owner |
| --- | --- | --- | --- |
| 🟦 1 | System, game loop and screens | `main.asm`, `data.asm`, `timer.asm`, `keyboard.asm`, `menu.asm`, `hud.asm` | **Saad** |
| 🟧 2 | Graphics and rendering | `graphics.asm`, `main.asm` (palette, sprites) | **Umer** |
| 🟩 3 | Gameplay logic | `player.asm`, `collis.asm`, `enemies.asm`, `level.asm`, `main.asm` (effects, score) | **Ahmed** |

## 🙏 Acknowledgements

The module headers in the source files credit **Mahad** and **Hassan** for the original module assignments of this codebase.

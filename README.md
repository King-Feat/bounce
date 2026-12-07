# Bounce

**A small physics viewer: three colored balls bounce around the window, rebounding off the walls and off each other.**

![Bounce in action](demo.gif)

## What it shows

A proof of concept for collision handling in Pygame:

- **Wall collisions:** each ball checks all four screen edges every frame and reverses its horizontal or vertical speed when it hits one.
- **Ball-to-ball collisions:** every pair of balls is checked each frame (1–2, 1–3, 2–3). When two balls touch, both reverse direction.
- **Sprite groups:** the balls are Pygame sprites managed in one group that clears, updates and redraws them at a steady 30 frames per second.
- Each ball has its own color, start position and speed, so their paths keep changing as they interact.

## Controls

None. Launch it and watch, like a screensaver. Close the window to exit.

## Requirements

- **Python 3.10 or newer**
- **pygame-ce** (or classic `pygame` on Python 3.13 and older)

```
py -m pip install pygame-ce
```

## Run it

```
cd Bounce
py bounce.py
```

## How the collision works

Collisions use each ball's bounding rectangle (`Rect.colliderect`), the standard fast check in 2D games. On contact, both balls flip their x and y velocity. It's a simple model rather than full physics: it doesn't account for mass, angle of impact or momentum transfer, which would be the natural next step.

## What I built

I wrote the Ball sprite class, the wall and ball-to-ball collision checks and the main loop.

# Bullet vs Wall

A small physics simulation built in November 2020 with p5.js and p5.play. A bullet is fired at a wall, and the result is shown by color.

## How it works

Each time the page loads, the bullet gets a random speed (120–321 m/s), a random weight (400–1500) and a random wall thickness (30–152). The bullet flies at the wall and stops on impact. The sketch then calculates the deformation:

```
deformation = 0.5 × weight × speed² / thickness³
```

The bullet changes color based on the result:

- 🔴 **Red**: deformation above 10
- 🟢 **Green**: deformation below 10

The bullet's speed is shown at the top of the screen. Reload the page for a new run with new numbers. A thicker wall makes the result drop sharply, because thickness is cubed.

## Files

- `sketch.js`: the whole simulation

## Run it

Open `index.html` in a browser.

## Tech

p5.js, p5.play, plain JavaScript

## Related

The same idea, with a car and a wall: [Cars-Dashing](https://github.com/FRidayrdj/Cars-Dashing)

## Notes

A learning project from 2020.

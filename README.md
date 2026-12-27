# Physics Lab

Ten benches, some sliders, and a cow that believes in you.

**Play it: https://shineyrbl-byte.github.io/physics-lab/**

![Physics Lab](screenshot.png)

## How to play

Here you get the answer and have to find the numbers. Throw a ladoo into a bucket, set a clock to two seconds, put a satellite on a perfect circle, and stop in front of a cow. Set the sliders and press Go. Fewer tries give more stars.

## How it works

Nothing uses a ready formula. Every bench moves in small steps of time, as in nature. The formulas are only in the tests, which check that the two agree. The last bench shows chaos: two pendulums that start almost the same and become strangers.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.

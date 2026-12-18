# Hall Pass Havoc

A retro PS1-style 3D school wrestling brawler that runs in the browser, on phones and computers.

The whole game is one file: `public/index.html`. There is no build step.

## Controls

| Action | Phone | Keyboard |
| --- | --- | --- |
| Move | Left stick | Arrows or WASD |
| Punch | Punch | Z |
| Kick | Kick | X |
| Slam, RKO, throw | Slam | C |
| Stomp | Stomp | V |
| Carry, stuff in locker, swirly | Carry | B |
| Block (hold) | Block | Shift |
| Dodge | Dodge | Space |
| Switch camera | White button | Q |
| Drink a Zap cola | Zap button | E |
| Menu | Menu | M |

All characters are made up.

## Putting it online with Cloudflare

Connect this repository to a Cloudflare Worker named `havoc`. Leave the build command empty and keep the deploy command as `npx wrangler deploy`. Every push to `main` then updates the live game.

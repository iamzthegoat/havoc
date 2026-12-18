# Hall Pass Havoc

A retro PS1-style 3D school wrestling brawler that runs in the browser, on phones and computers.

The whole game is one file: `public/index.html`. There is no build step.

## Controls

| Action | Phone | Keyboard |
| --- | --- | --- |
| Move | Left stick | WASD or arrows |
| Punch, kick, slam, stomp | Buttons | J, K, L, ; |
| Switch camera | White button | V |
| Menu (shop, bag, style) | Menu button | M |

## Putting it online with Cloudflare

Connect this repository to a Cloudflare Worker named `havoc`. Leave the build command empty and keep the deploy command as `npx wrangler deploy`. Every push to `main` then updates the live game.

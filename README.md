# Halowright

An original arcade game for the make.fun bounty
[Make the best arcade game](https://make.fun/bounty/best-arcade-game-20261201-2000).

You are a ringwright on the inner rim of a broken celestial halo. Drift-plates
orbit the well, heat through a gold temper peak, then dive at the sector you
stand in. Walk the rim, aim with the mouse, and throw rivets into each plate's
bright socket before it smashes the ring.

## Play

Serve the static cabinet and open it in a desktop browser:

```
node serve.ts
```

Then open http://localhost:8080

- **A / D** or **arrow keys** walk the rim
- **Mouse** aims
- **Click** or **Space** throws a rivet
- **R** or a click on the game-over board starts a new forge at once

Score sits at the top. Lives are counted in the top-left corner. The ring
(wave) number is in the top-right. A pin at peak temper raises a multiplier.
A perfect wave, with no smashed plates, pays a bonus. Game over shows the
final score and the reason the halo broke.

## Screenshots

Official cabinet shots are taken from these frozen hooks, each a real render
of the same simulation at 1280×720:

- http://127.0.0.1:8080/?shot=cover&seed=4
- http://127.0.0.1:8080/?shot=midplay&seed=4
- http://127.0.0.1:8080/?shot=threat&seed=4
- http://127.0.0.1:8080/?shot=over&seed=4

`window.__shotReady` becomes true when the frame is drawn. The first image
by name is the cover.

## License

MIT. See [LICENSE](LICENSE).

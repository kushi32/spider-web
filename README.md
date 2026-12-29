<div align="center">

# 🕷️ spider-web

![demo](assets/demo.gif)

[![live demo](https://img.shields.io/badge/live-demo-b7a6e8?style=for-the-badge)](https://kushi32.github.io/spider-web/)
[![stars](https://img.shields.io/github/stars/kushi32/spider-web?style=for-the-badge&color=f5c2e7)](https://github.com/kushi32/spider-web/stargazers)
[![last commit](https://img.shields.io/github/last-commit/kushi32/spider-web?style=for-the-badge&color=a6e3a1)](https://github.com/kushi32/spider-web/commits)

</div>

A spider that lives on a webpage. It chases a fly at your cursor,
legs stepping in a real alternating gait, and spins silk webs
anchored to the letters and cards on the page. Stop moving and it
falls asleep. Press DEL to clear the webs.

## inspiration

Inspired by a reel by design4me__ showing a spider that chases the
cursor and spins webs all over an archive page, built with AI.
This version recreates that idea, then personalises it: calm navy,
lavender, moon and stars, project cards, cute doodles.

<details>
<summary><b>how it works</b></summary>

- Canvas spider with inverse-kinematics legs, alternating tetrapod gait
- Silk strands simulated with spring physics, anchored to real page elements
- Idle crossfade to a cute front-facing head, blink, then sleep with rising z's
- DEL clears webs, silk dissolves into falling specks
- No libraries, one HTML file per version

</details>

<details>
<summary><b>versions</b></summary>

- `index.html` — personalised version, "curious", live above
- `found.html` — first recreation, royal blue "found"

![found version](assets/demo-found.gif)

</details>

Open either file in a browser, or visit the live demo.

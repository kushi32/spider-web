<div align="center">

![banner](assets/banner.svg)

[▶ live demo](https://kushi32.github.io/spider-web/)

![demo](assets/demo.gif)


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

## what i learned

- inverse kinematics for legs that step in an alternating tetrapod gait
- spring physics for silk strands that feel stretchy instead of rigid
- anchoring webs to real page elements so the spider feels like it lives on the page




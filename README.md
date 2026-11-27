# Cat & Dog Vision Simulator

A static, single-page 3D toy for seeing the world the way a pet does. Explore a two-storey terrace house as an orange-and-white cat, a Shiba Inu or either of their two owners. As a pet you can compare animal and human vision. As an owner you can walk through the same rooms at adult eye height, pet both animals and fill their bowls. The game supports English and Chinese.

**Live:** https://chengwq95.github.io/cat-dog-vision-simulator-v2/

## Preview

Choose from four characters on the start screen. On a phone, the complete game title stays visible above the choices and in the toolbar during play. [Compare the mobile screens.](docs/mobile-role-picker.jpg)

The family now has a cane console in the hall, a tea trolley beside the dining room, a lounge chair in the living room and a sewing table and linen chest upstairs. [See the playable owners and their home.](docs/family-home.jpg)

The orange-and-white tabby and Shiba Inu, before and after the model rebuild. Each row shows the same animal from the same camera angle.

![Previous and rebuilt 3D models of the cat and dog](docs/pet-models.jpg)

The dining room, kitchen sink and bedroom before and after the furniture rebuild, rendered from the same positions in human vision. [See the dining chair placement from above.](docs/dining-layout.jpg)

![Original and rebuilt dining set, sink and bed, with the original rooms on the left](docs/interiors.jpg)

The garage motorcycle, the two people, the upstairs rooms and the kitchen feeding station.

![The step-through motorcycle, kitchen owner, neighbour, bookcase, acoustic guitar, drying rack and pet bowls](docs/daily-life.jpg)

The utility area has a bound grass broom, a low-lipped dustpan, a cotton mop with a wringer pail, and a litter tray with a slotted scoop. [Compare the old and new household models from the same positions.](docs/household-tools.jpg)

The porch and upstairs windows look onto a Malaysian terrace street with rain trees, tropical almond trees, tiled roofs and planted verges. The neighbour follows the dips in the pavement at each driveway. [Compare the street, trees and window view.](docs/street-models.jpg)

Indoors, the family shrine has carved woodwork and red votive lamps, the robot vacuum has a rotating side brush, and the ball of yarn rolls with its wound strands. [Compare the plants, living room, study and kitchen details.](docs/house-details.jpg)

The living room TV plays a 16-second wildlife programme during the day. [Watch the egrets and kingfisher sequence.](docs/river-programme.gif)

**Side by side** — drag the handle: human vision on the left, cat vision on the right. The red and green cushions collapse into a similar yellow-brown for the cat; blue and yellow stay distinct.

![Human vision and cat vision side by side](docs/compare.jpg)

| Dog vision, 3rd person | Lights off |
|---|---|
| ![The dog in the kitchen with its owner](docs/dog-kitchen.jpg) | ![Night: human vision is almost black, cat vision still sees the room](docs/night.jpg) |

---

## What changes between eyes

| | Human | Cat | Dog |
|---|---|---|---|
| **Colour** | Full colour | Two cone types: red and green merge into yellow-brown | Two cone types, slightly more saturated than a cat |
| **Sharpness** | Sharp | About 1/6 of a human; distance blurs, and so does anything at the nose | About 1/4 of a human; nothing closer than half a metre is in focus |
| **Field of view** | Narrow | Wide (~200°), edges pulled in | Widest (~240°) |
| **Night** | Almost black | Tapetum amplifies faint street and altar light | Brighter than a human, dimmer than a cat |
| **Eye height** | About 1.5 m when playing as an owner | About 25 cm | About 50 cm |

## Features

- **Four playable characters.** Choose the cat, dog, female owner or male owner at the start. Use **R** to choose again. Each character stays where you leave them during the session.
- **Real vision shader**, not a CSS filter: the scene is rendered with depth, then a full-screen shader applies dichromatic colour, depth-based blur, wide-angle warp, night gain and grain, and a slight glow on things that move while you hold still.
- **Three views**: 1st person, 3rd person (the camera keeps out of walls and furniture) and **CCTV** — four security cameras with a Malaysia-time timestamp and infrared at night.
- **Compare** mode with a draggable split, **Day / Lights off** and **Rain**.
- **12 pet to-dos**: knock things off the table, bat the yarn, scratch the sofa, crawl into the box, eat kibble, catch the gecko, ride the robot vacuum, watch the bird from the upstairs windowsill, nap on the bed, survey from the car roof, rub against your owner, greet the passer-by at the gate.
- **Feeding** — the cat eats from the shallow green bowl and the dog from the larger terracotta bowl, with water between them. Each animal has its own portions and meal to-do. Press **E** near your bowl to eat. Nuzzle either owner for a refill or switch to an owner and top up the bowl yourself.
- **Realistic Japanese / East Asian PBR `.glb` couple, flowing skirt cloth physics & Nordic-Japanese PBR furniture.** The boyfriend, girlfriend and street passer-by are sculpted, rigged East Asian `.glb` characters driven by hemisphere-continuous optical motion-capture animations (`AnimationMixer` multi-action weight blending with stride-matched ground speeds, live head/eye gaze tracking and blinking). The boyfriend has soft layered bangs and wears a crisp white crew-neck tee, slim warm-khaki chinos and white sneakers — chopping vegetables, checking the wok, relaxing on the sofa with a mug of coffee watching the wildlife TV programme, petting the animals and working at the upstairs study desk before sleeping upstairs at night. The girlfriend has soft airy bangs and wears a pastel sky-blue sakura-daisy A-line floral dress rigged with 8 radial 2-bone cloth chains (`Bip01 Skirt_0A/B..7A/B`) for real-time spring-damper breeze/stride billow and anti-clip lap drape, reading her pattern book, relaxing in the mid-century reading nook or sofa, and sewing upstairs. Core interior hero pieces — the 3-seater white-oak & oatmeal bouclé sofa with 4 dichromacy linen cushions, slatted oak media console, oak coffee table, Hiroshima oak dining set, multi-door champagne-steel refrigerator, Vienna-cane oak bed with washed sage-linen duvet, upstairs teal loveseat and sculpted walnut lounge armchairs — use multi-map PBR `.glb` models (albedo, metallic-roughness and tangent-space normal maps). Take control of either owner to explore, sit on sofas and chairs across the house, or finish five tasks together: pet the cat and dog, tend to their two bowls and share a warm hug with your partner. Outside, a neighbour walks along the street and waves at the pets.
- **Live details** — the living room TV alternates between egrets in flight and a kingfisher diving from its perch. Switching the lights off pauses the programme. The standing fan oscillates upstairs, the clocks show the time and the wall calendar shows today's date.
- **Collision everywhere**: furniture, small objects, stairs and the car all block the body, head and tail, with an automatic way out if you ever get wedged.
- **EN / 中文** interface switch in the top bar. It follows your browser language until you choose, and your choice is saved in your browser (`localStorage`). Add `?lang=en` or `?lang=zh` to a link to open it in a given language.
- **Quality**: **High quality** renders at 2× resolution with sharp shadows; **Smooth** turns shadows off. If the frame rate drops below 40 fps, the page lowers its resolution automatically.

## Controls

| Key | Action |
|---|---|
| **W A S D** | Walk (hold **Shift** to run) |
| **Mouse** | Click the scene, then move the mouse to look around; **Esc** releases |
| **Space** | Jump as a pet or take a small hop as an owner |
| **E** | Use the nearby interaction. Pets can also meow or bark |
| **Q** | Switch between the two pets or the two owners |
| **R** | Open the four-character picker |

On a touchscreen, use the left stick to walk or push it to the edge to run. Swipe the scene with another finger to look around. Tap ⤴ to jump. Tap 🐾 as a pet or ✋ as an owner to interact. Open **Settings → Character** to choose another character. Settings also contains the camera and vision controls. In Compare mode, drag the round handle to move the divider.

## How to use

No build step required. Open the live GitHub Pages site in a mobile or desktop browser with WebGL, or serve the folder locally with any static HTTP server (for example `python3 -m http.server 8766`) so the browser can load the `.glb` character and furniture models under `assets/models/`.

## Deploy to GitHub Pages

1. Repository **Settings → Pages**
2. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`
3. Save and wait 1–2 minutes, then open `https://chengwq95.github.io/cat-dog-vision-simulator-v2/`

## License & Credits

- Code: [MIT](LICENSE).
- 3D character base meshes & optical motion-capture clips: adapted from [Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) ([MIT License](https://github.com/microsoft/Microsoft-Rocketbox/blob/master/LICENSE.md)).
- 3D PBR interior furniture & plant assets: [Poly Haven](https://polyhaven.com/models) (CC0 1.0 Public Domain).

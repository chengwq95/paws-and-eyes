# Paws & Eyes

An interactive, single-page 3D experience for seeing everyday home life through the eyes of a cat, a dog, or their human companions. Explore a sunlit two-storey Malaysian terrace house as an orange-and-white tabby, a Shiba Inu, or either of their two owners — switching seamlessly between scientifically modelled pet vision and full-colour human sight in English or Chinese (`EN / 中文`).

**Live Demo:** https://chengwq95.github.io/paws-and-eyes/

![Living room overview with the female owner seated on the white-oak and bouclé sofa, the male owner petting the cat, and the Shiba Inu nearby](docs/living-room.jpg)

---

## Preview

### Inside the Two-Storey Home

Walk freely across honed limestone tiles downstairs and warm oak planks upstairs — from the living room with its 3-seater white-oak & oatmeal bouclé sofa, slatted media console and cane hall table, through the Hiroshima oak dining room and sage-green kitchen, up to the sunlit master bedroom, study corner and sewing nook.

| Dining Room & Kitchen | Upstairs Master Bedroom |
|---|---|
| ![The female owner in the dining room beside the Hiroshima oak dining set, tea trolley, kitchen counter and multi-door refrigerator](docs/dining-kitchen.jpg) | ![Upstairs master bedroom with Vienna-cane oak double bed, sage-linen duvet, cane wardrobe and sunlit oak flooring](docs/upstairs-bedroom.jpg) |

During the day, the wall-mounted living room TV cycles through a 16-second wildlife programme featuring river egrets and a diving kingfisher ([view TV loop](docs/river-programme.gif)).

### Seeing Through Different Eyes

In **Compare** mode, drag the centre handle left or right to compare human and pet vision in real time. Because cats and dogs are dichromats with two cone types instead of three, the red and green linen cushions merge into warm yellow-browns while the blue and yellow cushions remain distinct.

![Side-by-side split screen comparing full-colour human vision on the left with dichromatic, wide-angle cat vision on the right](docs/vision-compare.jpg)

| Lights Off — Tapetum Night Vision | Dog Vision — 3rd Person |
|---|---|
| ![Night split view: human vision on the left is nearly pitch dark while cat vision on the right amplifies faint light](docs/night-vision.jpg) | ![3rd-person dog vision showing the Shiba Inu beside both owners in the living and dining area](docs/dog-vision.jpg) |

| Four Playable Roles | Home CCTV Cameras |
|---|---|
| ![Character selection modal offering Cat, Dog, Male owner and Female owner](docs/role-picker.jpg) | ![CCTV security feed CAM 01 LIVING ROOM with Malaysia-time stamp watching the house and pets](docs/cctv-living-room.jpg) |

---

## How Vision Differs

| Trait | Human | Cat | Dog |
|---|---|---|---|
| **Colour** | Trichromatic full colour | Dichromatic — red & green merge into yellow-brown; blue & yellow stay clear | Dichromatic — similar red-green merge with slightly warmer saturation |
| **Visual acuity** | Sharp across near and far distances | ~1/6 of human acuity; distant details soften and objects right at the nose blur | ~1/4 of human acuity; anything closer than ~50 cm loses focus |
| **Field of view** | Narrower standard perspective | Wide (~200°) with gentle barrel pull at the edges | Widest (~240°) wrap-around perspective |
| **Night vision** | Almost blind with the lights off | Tapetum lucidum amplifies faint street and shrine light | Much brighter than human sight, slightly dimmer than a cat |
| **Motion cue** | Standard | Subtle luminance highlight on moving objects (fan, gecko, bird) when holding still | Subtle motion highlight when holding still |
| **Eye height** | ~1.5 m when playing as an owner | ~25 cm above the floor | ~50 cm above the floor |

---

## Features

- **Four playable characters** — Start as the orange-and-white cat, the Shiba Inu, the male owner, or the female owner. Press **Q** to swap between the two pets (or between the two owners), or **R** to open the character picker at any time. Everyone stays right where you left them.
- **Depth-aware WebGL vision shader** — Rather than a flat CSS filter, the scene renders with a depth buffer into a custom post-processing pass that computes cone-response colour matrices, depth-of-field acuity blur (both far blur and near-nose defocus), wide-angle barrel distortion, low-light tapetum amplification with sensor grain, and stationary motion highlights.
- **Three camera modes** — **1st person**, collision-aware **3rd person**, and **CCTV** (four ceiling cameras across the living room, dining/kitchen, master bedroom, and car porch with live `MYT` timestamps and night infrared).
- **Expressive `.glb` characters & cloth physics** — Both owners and the street passer-by are rigged East Asian 3D characters animated via multi-action motion-capture blending, stride-matched walking speeds, live head/eye gaze tracking, and natural blinking. The female owner's pastel floral dress is driven by an 8-chain radial spring-damper cloth rig (`16` skirt bones) that billows with movement and drapes cleanly when seated.
- **Nordic-Japanese PBR interiors** — Hero furniture pieces (the 3-seater white-oak & bouclé sofa, coffee table, slatted TV console, curved-back oak dining set, multi-door champagne-steel refrigerator, Vienna-cane oak bed, upstairs teal loveseat, and walnut lounge armchairs) use multi-map PBR `.glb` assets with albedo, roughness-metallic, and normal maps.
- **12 pet activities & 5 owner tasks** — As a pet: knock cups off tables, bat the yarn ball, scratch the sofa, curl up inside the cardboard box, eat kibble, pounce on the wall gecko, ride the robot vacuum, watch the bird from the upstairs windowsill, nap on the bed, hop onto the car roof, nuzzle your owners for a meal refill, and greet the neighbour at the gate. As an owner: sit anywhere in the house, pet both animals, refill their food bowls, and share a hug with your partner.
- **Bilingual UI (`EN / 中文`) & adaptive performance** — Follows your browser language automatically or switches instantly from the top bar (or via `?lang=en` / `?lang=zh`). **High quality** renders at 2× pixel ratio with crisp shadows; **Smooth** disables shadows, and resolution scales down automatically if frame rate dips below 40 fps.

---

## Controls

### Keyboard & Mouse

| Key | Action |
|---|---|
| **W A S D** | Move (hold **Shift** to run) |
| **Mouse** | Click the scene to look around (**Esc** releases pointer lock) |
| **Space** | Jump onto furniture and ledges as a pet, or hop / stand up as an owner |
| **E** | Context interaction (swipe, eat, sit, pet, refill bowl, hug, or meow/bark) |
| **Q** | Quick-switch between Cat ↔ Dog or Male ↔ Female owner |
| **R** | Open the 4-character selector |

### Touchscreen

- **Left virtual stick**: drag to walk, push to the outer rim to run.
- **Swipe anywhere on the scene**: look around.
- **⤴ / 🐾 (or ✋)**: jump and interact.
- **Settings (⚙)**: switch characters, camera views, vision modes, lighting, rain, and graphics quality.

---

## Run Locally

No build tools or package install required. Because `.glb` 3D models are loaded over `fetch`, serve the root folder with any static HTTP server:

```bash
git clone https://github.com/chengwq95/paws-and-eyes.git
cd paws-and-eyes
python3 -m http.server 8766
```

Then open `http://localhost:8766/` in any WebGL-capable desktop or mobile browser.

---

## License & Credits

- **Source code:** [MIT License](LICENSE).
- **Character base meshes & optical motion-capture clips:** adapted from [Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) ([MIT License](https://github.com/microsoft/Microsoft-Rocketbox/blob/master/LICENSE.md)).
- **Selected PBR interior props & plants:** [Poly Haven](https://polyhaven.com/models) (CC0 1.0 Public Domain).

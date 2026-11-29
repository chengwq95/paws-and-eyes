# Paws & Eyes

Explore a two-storey Malaysian terrace house through the eyes of a cat, a dog, or one of their human companions. See the same room from floor level, compare how colours change, and switch off the lights to see what each character can make out after dark.

**[Play the live demo](https://chengwq95.github.io/paws-and-eyes/)** · English / 简体中文 · Keyboard and touch controls

![An orange-and-white tabby, a Shiba Inu, and their two owners in the living room](docs/living-room.jpg)

## Explore the house

- **Play as four characters.** Roam as an orange-and-white tabby, a Shiba Inu, or either owner. Each character stays where you left them when you switch.
- **Discover pet and owner interactions.** Bat a yarn ball, curl up in a cardboard box, or ride the robot vacuum as a pet. As an owner, sit down, pet either animal, and refill their bowls.
- **Change how you see the scene.** Use first-person view to see from your character’s eye height, third-person view to watch them move, or one of four CCTV feeds to watch the house. Try different lighting and rain settings.
- **Look closely at the models.** Rigged human characters use blended motion-capture animations, gaze tracking, and blinking. The floral dress has a spring-driven skirt rig that responds to walking and sitting. Physically based materials bring out details in the oak furniture, cane panels, and fabric upholstery.

| Dining room and kitchen | Upstairs bedroom |
| --- | --- |
| ![Oak dining furniture and a sage-green kitchen](docs/dining-kitchen.jpg) | ![Cane bed and wardrobe on the upstairs oak floor](docs/upstairs-bedroom.jpg) |

## Compare human and pet vision

Select **Compare** and drag the divider across the room. Start with the sofa cushions to see how the colour palette shifts, then turn off the lights and compare the detail visible on each side.

| Effect | Human view | Cat and dog views |
| --- | --- | --- |
| Colour | Full-colour baseline | Blue and yellow are easier to distinguish. Red and green shift towards similar tones. |
| Focus | Sharper near and distant detail | Distant detail softens, and objects held very close to the nose blur. |
| Perspective | Higher viewpoint | Lower viewpoints and wider angles change how large nearby furniture appears. |
| Low light | Darker with the lights off | Faint ambient light is amplified, with a stronger effect in cat mode. |

The simulation uses a depth-aware WebGL post-processing pass for colour remapping, distance-dependent blur, wide-angle distortion, low-light amplification, and subtle highlights on moving objects. These effects illustrate differences in vision through a simplified model.

| Human and cat vision in daylight | Human and cat vision after dark |
| --- | --- |
| ![Split view showing human colour and simulated cat colour in the living room](docs/vision-compare.jpg) | ![Split view comparing human and simulated cat vision with the lights off](docs/night-vision.jpg) |

## Controls

| Input | Action |
| --- | --- |
| **W A S D** / **Shift** | Move / run |
| **Click scene + mouse** / **Esc** | Look around / release the pointer |
| **Space** | Jump, hop, or stand up |
| **E** | Interact with a nearby object or character |
| **Q** | Switch between the two pets or between the two owners |
| **R** | Open the character picker |

On a touchscreen, use the left joystick to move and swipe the scene to look around. Use the on-screen buttons to jump or interact. Open **Settings** to change character, camera, vision, weather, lighting, or graphics quality.

## Run locally

The project runs as a static site. Serve it over HTTP so the browser can load the 3D assets.

```bash
git clone https://github.com/chengwq95/paws-and-eyes.git
cd paws-and-eyes
python3 -m http.server 8766
```

Open [http://localhost:8766/](http://localhost:8766/) in a WebGL-capable browser. If the scene feels slow, switch graphics quality to **Smooth**.

## License and credits

- Source code is available under the [MIT License](LICENSE).
- Human character base meshes and motion-capture clips are adapted from [Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) ([MIT License](https://github.com/microsoft/Microsoft-Rocketbox/blob/master/LICENSE.md)).
- Selected interior props and plants are from [Poly Haven](https://polyhaven.com/models) (CC0).

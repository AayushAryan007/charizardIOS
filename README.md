<p align="center">
  <img src="docs/banner.png" alt="Charizard AR: point your iPhone at an image and a 3D Charizard lands on it" width="100%" />
</p>

<p align="center">
  <img alt="Unity 6" src="https://img.shields.io/badge/Unity-6000.6.2f1-000000?logo=unity&logoColor=white" />
  <img alt="AR Foundation" src="https://img.shields.io/badge/AR%20Foundation-6.6-ff6a2a" />
  <img alt="ARKit" src="https://img.shields.io/badge/ARKit-iOS-0a84ff?logo=apple&logoColor=white" />
  <img alt="C#" src="https://img.shields.io/badge/C%23-scripts-7b3fe4?logo=csharp&logoColor=white" />
</p>

# Charizard AR

An iOS augmented reality game built in Unity. Point the iPhone camera at the reference image and a 3D Charizard appears above it, hovering. Push the on-screen joystick and it turns to face that way and flies across your real room.

<p align="center">
  <img src="docs/interface.png" alt="Two iPhone screens. Step 1: the camera sees the printed reference image and Charizard hovers above it. Step 2: the joystick is pushed up and to the right and Charizard flies that way." width="88%" />
</p>

<p align="center">
  <img src="docs/turntable.gif" alt="Charizard turning slowly in its hover animation" width="300" />
  <br /><sub>The model's hover loop, the idle state in the app.</sub>
</p>

## How it plays

1. **Scan.** Point the camera at the printed reference image. ARKit recognises it and Charizard spawns on top of it.
2. **Hover.** With the joystick at rest, Charizard plays its *Hover* loop in place.
3. **Fly.** Push the joystick. Charizard turns to face the direction you push, moves across the room at a steady speed, and switches to its *Fly* animation. Let go and it hovers again.

## How it works

```mermaid
flowchart LR
    cam[iPhone camera] --> arkit[ARKit via AR Foundation]
    lib[(Reference image library<br/>26 × 14.6 cm)] --> tim[ARTrackedImageManager]
    arkit --> tim
    tim -- new image found --> spawner[ARTrackedImageSpawner]
    spawner -- Instantiate --> prefab[Charizard prefab]
    joy[Fixed Joystick] --> ctrl[CharizardController]
    ctrl -- velocity --> rb[Rigidbody]
    ctrl -- facing --> prefab
    ctrl -- fly flag --> anim[Animator: Hover ⇄ Fly]
    rb --> prefab
    anim --> prefab
```

| Piece | What it does |
| --- | --- |
| [`ARTrackedImageSpawner.cs`](Assets/scripts/ARTrackedImageSpawner.cs) | Listens to AR Foundation's `ARTrackedImageManager` and spawns the Charizard prefab on each newly detected reference image. |
| [`CharizardController.cs`](Assets/scripts/CharizardController.cs) | Reads the Fixed Joystick every physics step, sets the Rigidbody's velocity (gravity off, so it stays airborne), turns the model with `Atan2` to face the direction of travel, and toggles the Animator between Hover and Fly. |
| `CharizardController.controller` | Animator with two states from the model's airborne set: **Hover** (`defaultwait01_loop`) and **Fly** (`run01_loop`). |
| `Charizard.asset` | The reference image library: one image, printed at **26 × 14.6 cm**. |

## Run it

You need a Mac with Xcode, and an ARKit-capable iPhone (iPhone 6s or newer).

1. Open the folder in **Unity Hub** with Unity **6000.6.2f1**. Unity regenerates `Library/` on first open, which takes a few minutes.
2. Open `Assets/Scenes/SampleScene.unity`.
3. **File → Build Profiles → iOS → Build**. Then open the generated Xcode project, set your signing team, and run it on the iPhone.
4. Print the reference image at about **26 × 14.6 cm** (or show it full-screen on a laptop), point the camera at it, and use the joystick to fly.

## Project layout

```
Assets/
  scripts/                        ARTrackedImageSpawner.cs, CharizardController.cs
  Scenes/SampleScene.unity        AR Session, XR Origin, Canvas with the Fixed Joystick
  CharizardPrefab.prefab          model + Rigidbody + Animator + controller
  Charizard.asset                 reference image library
  charizard2_006_legends_za/      model, textures, animations, Animator controller
  Joystick Pack/                  on-screen joystick (third-party)
docs/                             README images
```

## About the images

The pictures above are renders, not screen recordings from a phone. They were made with the project's own model and animation clips (Hover and Fly) and the same Fixed Joystick sprites the scene uses, placed over a simulated camera view of the printed reference image.

## Credits

- 3D model: "[Charizard 006 Legends ZA](https://sketchfab.com/3d-models/charizard-006-legends-za-661ea62da9b5405fb5b01407dd88bc47)" by [jimmyho905](https://sketchfab.com/jimmyho905), licensed under [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/).
- Joystick: [Joystick Pack](https://assetstore.unity.com/packages/tools/input-management/joystick-pack-107631) by Fenerax Studios.
- Reference image: Charizard wallpaper from [PixelsTalk](https://www.pixelstalk.net).
- Charizard and Pokémon are trademarks of Nintendo, Game Freak and Creatures. This is a non-commercial fan project for learning AR development.

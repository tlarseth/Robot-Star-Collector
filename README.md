# Robot Star Collector

A 3D platforming mini-game built in Unity based on the official **"Get Started with Unity"** in-editor tutorial template. In this project, you control a robot navigating a 3D environment of platforms, ramps, and obstacles to collect spinning stars.

## 🎮 Gameplay & Controls

* **Move:** `W` `A` `S` `D` or `Arrow Keys`
* **Jump:** `Spacebar`
* **Sprint / Run:** `Left Shift`
* **Look / Camera:** `Mouse`

## ✨ Features

* **Third-Person Robot Controller:** Pre-configured character movement, jumping, and camera tracking inside a 3D obstacle course.
* **Collectible Stars:** Rotating star prefabs using trigger colliders (`OnTriggerEnter`) to detect player pickup.
* **Score & UI Tracking:** Real-time HUD counter displaying collected or remaining stars.
* **Level Design:** Modular platforms, slopes, and elevated structures built using Unity's Transform tools and Prefab workflow.

## 🛠️ Built With

* **Engine:** Unity (Universal Render Pipeline / 3D Core)
* **Language:** C# / ShaderLab
* **Template:** Unity Hub – *Get Started with Unity*

## 🚀 Getting Started

To run or modify this project locally:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/tlarseth/Robot-Star-Collector]
   ```
2. **Open in Unity Hub:**
   * Launch **Unity Hub** and click **Add > Add project from disk**.
   * Select the cloned `Robot-Star-Collector` folder.
3. **Load the Main Scene:**
   * In the Unity Editor's **Project** window, navigate to `Assets/Scenes/` and double-click the main scene file.
   * Press the **Play** button at the top of the editor to test the game.

## 📚 What I Learned

* Navigating the Unity Editor interface (**Scene**, **Game**, **Hierarchy**, **Inspector**, and **Project** windows).
* Manipulating 3D objects using Transform tools (Move, Rotate, Scale).
* Creating, modifying, and reusing **Prefabs**.
* Implementing basic trigger collisions and score tracking in C#.

## 📝 Future Improvements

* [ ] Add sound effects and particle bursts upon collecting a star.
* [ ] Add a level-complete screen when all stars are collected.
* [ ] Add a timer for added difficulty
* [ ] Add a "You Win!!!" for when all stars are collected
* [ ] Add a game over for when you fail to collect all stars in time
* [ ] Add a barrier around edge of ground, and a game over for when you fall off one of the platforms
* [ ] Add an enemy that chases you like playing tag that if they touch you, it is game over

---

*Created by [@tlarseth](https://github.com/tlarseth)*

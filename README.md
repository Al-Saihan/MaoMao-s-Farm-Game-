# 🐱 MaoMao's Farming Simulator 🌾

A 3D interactive farming simulation game built from scratch in Python using **PyOpenGL** and **GLUT**. Step into the paws of **MaoMao** the cat humanoid, manage your farm, plant and harvest crops, raise livestock, and trade goods at the shop!

---

## Features

* **3D Character & Environment:** Custom-modeled 3D character (MaoMao with animated walking mechanics and tail movement), fully modeled farm house, barn, chicken coop, and interactive truck shop.
* **Farming Mechanics:** Interactive crop plots supporting **Wheat** and **Carrots**. Plant, water using your bucket near the pond, watch them mature, and harvest for profit.
* **Livestock Management:** Manage and house chickens and cows that dynamically produce eggs and milk over time.
* **Dynamic Day-Night Cycle:** Real-time clock progression transitioning between day and night aesthetics with custom lighting/color gradients.
* **Economy & Shop System:** Earn daily allowances, buy seeds and animals, upgrade water capacity, and sell harvested goods at the mobile shop (Truck-kun).
* **Interactive UI & Cheat Modes:** Complete HUD displaying inventory, balance, time, day status, and an interactive toggleable instruction menu. Plus, a secret cheat mode (`C` key) for unlimited resources!

---

## Controls

| Key / Action | Function |
| :--- | :--- |
| **W, A, S, D** | Move MaoMao (Forward, Left, Backward, Right) |
| **Left / Right Arrow Keys** | Rotate Camera view |
| **Q** | Plant Wheat (requires Wheat Seeds) |
| **E** | Plant Carrot (requires Carrot Seeds) |
| **R** | Toggle Water Bucket Mode |
| **Left Mouse Click** | Fill Water Bucket (near the pond) / Interact with Shop Menu |
| **Right Mouse Click** | Water active crop slots |
| **T** | Harvest mature crops |
| **C** | Toggle Cheat Mode |
| **V** | Toggle Top-Down View |
| **F** | Open / Close Shop (when standing near the truck) |
| **I** | Show / Hide Instructions HUD |
| **ESC** | Exit Game |

---

## Prerequisites & Installation

To run this project locally, ensure you have Python installed along with the required PyOpenGL bindings.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Al-Saihan/MaoMao-Farm-Game.git
   cd MaoMao-Farm-Game
   ```

2. **Install dependencies:**
   ```bash
   pip install PyOpenGL PyOpenGL_accelerate
   ```

3. **Run the game:**
   ```bash
   python sec15_23301293-23301219-23301330_summer2025.py
   ```

---

## Project Architecture & Modules

The codebase is structured using clean object-oriented programming principles in Python:
* **`Player` Class:** Handles character geometry, transformations, and walking animations.
* **`Plot` & Crop Logic:** Manages individual farming slots, watering counts, and growth states.
* **`Shop` & `Truck`:** Manages the economy, inventory transactions, and user purchasing interface.
* **`Cow` & `Chicken` Classes:** Renders livestock and manages daily production logic.
* **Collision & Boundary System:** Custom vector math and cross-product boundary line checks (`BorderLine`) to restrict player movement within valid map zones.

---

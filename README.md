# Pedal Quest 🚴‍♂️

An endless runner game powered by a real-world **traditional bicycle** turned into a stationary bike controller. Pedal harder to go faster, steer your handlebars to dodge oncoming traffic, and see how far you can ride!

---

## 🎮 Gameplay

Inspired by classic endless runners like *Subway Surfers*, the goal is simple: **ride as far as you can without crashing.**

* **Dodge Traffic:** Weave between lanes to avoid incoming cars and road hazards.
* **Real-Time Speed:** Your in-game speed directly matches how fast you pedal the rear wheel.
* **Endless Challenge:** The road stretches on infinitely, testing both your reflexes and your cardio.

---

## 🚲 Hardware Controller Setup

This game uses a custom contraption that mounts a traditional bicycle in a stationary position and translates physical inputs into standard keyboard commands (`W`, `A`, `D`).

| Physical Action | Sensor / Contraption Input | Mapped Key | In-Game Action |
| :--- | :--- | :---: | :--- |
| **Rear wheel spin** | Rotational / speed sensor | `W` | Accelerate / Move forward (scales with RPM) |
| **Turn handlebars left** | Angle / steering sensor | `A` | Steer / Move left |
| **Turn handlebars right** | Angle / steering sensor | `D` | Steer / Move right |

> **Testing without a bike?** You can also play using a standard keyboard with the `W`, `A`, and `D` keys.

---

## ✨ Features

* **Bike-as-a-Controller Support:** Seamless plug-and-play mapping for `W`, `A`, `D` HID inputs.
* **Dynamic Lane Dodging:** Responsive left/right steering tied to handlebar angle.
* **Traffic Obstacles:** Randomly spawned cars across lanes to keep every run fresh.
* **Distance Tracking:** Score increases based on how far you travel before a collision.

---

## 🚀 Getting Started

### Prerequisites
* The game executable or project engine files.
* A traditional bike mounted on the stationary contraption connected via USB/HID (or a standard keyboard for testing).

### How to Play
1. Mount the bike securely in the stationary stand and ensure the sensors are aligned and powered on.
2. Launch **Pedal Quest**.
3. Start pedaling (`W`) to accelerate into the lanes.
4. Turn the handlebars left (`A`) or right (`D`) to dodge oncoming cars.
5. Try to beat your high score distance!

---

## 🛠️ Controls Summary

* **`W` (Pedal):** Drive forward / control speed
* **`A` (Steer Left):** Move to the left lane
* **`D` (Steer Right):** Move to the right lane

---

## 📝 License

Distributed under the MIT License. See `LICENSE` for more information.

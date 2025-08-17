# Boids Swarm Simulation with Interactive UI

This project simulates **swarm intelligence** using the classic **Boids algorithm** in Python and Pygame.

Each agent (boid) follows three simple rules:
- **Separation** – avoid crowding nearby agents
- **Alignment** – match direction with neighbors
- **Cohesion** – move toward the group center

---

## 🎮 Features

- Real-time visual simulation of flocking behavior
- Adjustable behavior strengths (separation, alignment, cohesion)
- Adjustable perception radius (boid scale)
- Dynamic UI panel
- Reset the simulation with `R`
- Smooth rendering using Pygame

---

## 🔧 Controls

| Key         | Action                                |
|-------------|----------------------------------------|
| `U`         | Toggle parameter panel (UI)            |
| `R`         | Reset boids with current parameters    |
| `ESC`       | Exit the simulation                    |
| `SPACE`     | Optional custom event (if implemented) |
| `←/→`       | Decrease/Increase perception radius    |
| `↑/↓`       | Increase/Decrease behavior strength    |
| `Mouse`     | Click buttons or sliders in UI         |

> All parameters can be adjusted live using the panel on the right side of the screen.

---

## Getting Started

### Requirements
- Python 3.8+
- Pygame

## How to run

1. Clone this repo
2. Create a venv:
```
python -m venv venv
```
3. Activate the venv
```
venv\Scripts\Activate.ps1
```
4. Install dependencies:
```
pip install -r requirements.txt
```
5. Run the program:
```
python main.py
```

## Expected output:

### Alignment
Notice the behaviour when alignment is selected. The nodes start to form clusters.
![alignment](artfacts/Screenshot%202025-05-21%20190053.jpg)


### Seperation
Notice the behaviour when alignment is selected. The nodes spread out.
![separation](artfacts/Screenshot%202025-08-11%20194551.jpg)

### Cohesion
Notice the behaviour when alignment is selected. The nodes start to follow each other.
![separation](artfacts/Screenshot%202025-02-22%20151428.jpg)
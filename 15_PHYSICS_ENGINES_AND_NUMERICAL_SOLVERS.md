# Category 15 — Physics Engines & Numerical Solvers

This benchmark category evaluates an AI model's applied mathematics, computational physics, rigid body mechanics, SAT (Separating Axis Theorem) collision detection, and numerical integration capabilities.

---

## 🧪 Benchmark Prompt 15.1: 2D Rigid Body Physics Engine with SAT Collision & Impulse Resolution

- **Difficulty:** Nightmare / Frontier
- **Target Capability:** Computational Physics, Separating Axis Theorem (SAT), Impulse-Based Contact Resolution, Verlet Integration.

### Prompt Text:
```text
Build a complete 2D Rigid Body Physics Engine in Python (`physics2d_engine.py`) without third-party physics libraries (no PyGame, Box2D, pymunk).

Engine Specifications:
1. Rigid Bodies:
   - Support `Circle` and oriented `Polygon` / `Box` bodies with mass, moment of inertia, restitution (bounciness), friction, velocity, angular velocity, position, and orientation angle.
2. Collision Detection:
   - Circle vs Circle, Circle vs Box.
   - Polygon vs Polygon: Separating Axis Theorem (SAT) finding Minimum Translation Vector (MTV) and contact manifold points.
3. Impulse-Based Collision Resolution:
   - Compute normal impulse scalar $j$ considering restitution coefficient $e$ and inverse masses ($m_1^{-1} + m_2^{-1}$).
   - Apply linear and angular impulse vectors to update body velocities instantly.
   - Positional Correction (Slop adjustment) to prevent object sinking/penetration.
4. Numerical Integration:
   - Symplectic Euler or Verlet Integration advancing simulation state by timestep $\Delta t$.
5. Demo Simulation Harness:
   - Simulate a falling box colliding with an inclined static platform and bouncing off cleanly. Print body coordinates over 60 time steps.

Provide complete runnable Python code with zero missing math functions.
```

### Why AIs Struggle:
- **SAT Edge Case Projection:** Failing to project polygon vertices correctly onto edge normal axes during SAT tests, leading to missed collisions or phantom forces.

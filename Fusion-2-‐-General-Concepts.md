# Multiplayer Concepts for Fusion 2 in Unity

This guide outlines core multiplayer concepts tailored specifically for Fusion 2, a tick-based deterministic networking solution for Unity.

---

## 🌐 1. Network Architecture (Fusion-Specific)

| Term             | Fusion Concept                                                                 |
|------------------|--------------------------------------------------------------------------------|
| **NetworkRunner** | Core component that runs the simulation and manages network state.             |
| **Host Mode**     | A player acts as both client and server.                                       |
| **Shared Mode**   | Server-authoritative simulation for online play.                               |
| **Client Mode**   | Player connects to a server to receive state and send input.                   |
| **Simulation Types** | Modes like **Shared**, **Host**, **Simulation Server** define architecture. |

---

## 🧠 2. Authority & Ownership

| Term              | Fusion Concept                                                                |
|-------------------|--------------------------------------------------------------------------------|
| **Input Authority** | The client that provides input for an object (`NetworkObject.InputAuthority`). |
| **State Authority** | The system responsible for simulating the object (`NetworkObject.StateAuthority`). |
| **IsOwner**         | Boolean to check if the local player has input authority over an object.     |

---

## ⏱️ 3. Simulation & Timing

| Term               | Fusion Concept                                                              |
|--------------------|------------------------------------------------------------------------------|
| **Tick**            | The simulation step; progresses the world (`Runner.Tick`).                  |
| **Fixed Tick Rate** | Simulation ticks occur at a fixed rate (e.g., 60 ticks/sec).                |
| **Delta Time**      | Use `Runner.DeltaTime` instead of `Time.deltaTime`.                         |
| **Input Delay**     | Delay applied to input to compensate for lag.                               |
| **Resimulation**    | Replaying ticks to reconcile late input or state data.                      |

---

## 🏃 4. Synchronization & Movement

| Term                   | Fusion Concept                                                              |
|------------------------|------------------------------------------------------------------------------|
| **[Networked] Properties** | Sync variables automatically over the network, tick-aligned.             |
| **Input Prediction**    | Client simulates expected behavior locally with `OnInput()`.               |
| **Rollback**            | Rewinds to a previous tick and re-simulates.                               |
| **Interpolation**       | Smooths movement using past states.                                        |
| **Proxy Interpolation** | Used for visual smoothing of remote players.                              |

---

## 📦 5. Data Transmission

| Term                | Fusion Concept                                                                 |
|---------------------|---------------------------------------------------------------------------------|
| **RPCs**            | Remote procedure calls using `[Rpc]` attribute with custom targets/sources.     |
| **Input Structs**   | Custom data types sent per tick to represent player input.                      |
| **Snapshots**       | Stored states of the world per tick for rollback/resimulation.                  |
| **Lag Compensation**| Achieved using rewind + prediction.                                            |

---

## 👥 6. Player Management

| Term              | Fusion Concept                                                              |
|-------------------|-------------------------------------------------------------------------------|
| **PlayerRef**     | Unique identifier for each connected player.                                 |
| **SpawnObject()** | Spawns a `NetworkObject` into the simulation.                                |
| **DespawnObject()** | Removes a `NetworkObject` from the simulation.                            |
| **Connection Events** | Use `OnPlayerJoined()`, `OnPlayerLeft()` for lifecycle handling.        |

---

## 🧪 7. Debugging & Tools

| Term                     | Fusion Concept                                                       |
|--------------------------|-----------------------------------------------------------------------|
| **Fusion Stats Overlay** | Visual debugger for tick rate, delay, and bandwidth.                  |
| **Time Smoothing**       | Smooths simulation time across jitter.                               |
| **Network Debugger**     | Inspect authority, network state, prediction issues, etc.             |
| **Simulated Lag**        | Emulate bad network conditions for testing.                           |

---

## 🧠 Simulation Lifecycle in Fusion

1. **Input Gathered** via `OnInput()`
2. **Simulation Runs** in `FixedUpdateNetwork()`
3. **[Networked] State Updated**
4. **RPCs Triggered**
5. **Interpolated Rendering**

---

## ✅ Key Fusion Concepts to Master

- `NetworkRunner`: Controls the simulation.
- `NetworkObject`: Every synced object needs this.
- `NetworkBehaviour`: Like MonoBehaviour but for network logic.
- Tick-driven logic only — avoid using `Update()` for simulation.
- `[Networked]`, `OnInput()`, `OnInputMissing()`, `[Rpc]`: core to Fusion gameplay.


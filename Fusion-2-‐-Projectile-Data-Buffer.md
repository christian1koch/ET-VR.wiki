
# 🎯 Fusion 2 Projectile Data Buffer – Full Explanation

## 📌 What Are We Trying to Do?

In a multiplayer game, when a player fires a projectile (like a bullet or rocket), we want **every player** in the game to see the same result — even if there's **lag**.

However, sending every projectile's full state over the network **in real time** is:
- ❌ Slow (because of latency)
- ❌ Expensive (because of bandwidth)
- ❌ Not scalable (imagine 20 players firing 10 bullets/second = 200 objects syncing!)

So instead of sending **real-time movement**, Fusion 2 offers a smarter method: **Projectile Data Buffers**.

## 📦 What Is a Buffer?

A **buffer** is a temporary storage area — a collection of data.

- In this case, we’re using a **ring buffer**, which is like a circular list.
- Each time a player fires a projectile, we **store its fire data** (position, direction, etc) in the buffer.
- Other clients can **read from this buffer** and re-simulate or visualize the projectile on their own.

Think of it like a **projectile journal**:
> 🧠 “Every time I fire a bullet, I write down when, where, and how. Other players read my notes and draw their own bullet.”

## 🔁 Why Use a Buffer Instead of a Networked Object?

| Networked Object per Projectile | Projectile Data Buffer |
|------------------|----------------------------|
| Each bullet is a live object on the network | Only one main object stores all bullet data |
| Must sync transforms every tick | Just send small fire data once |
| High spawn delay and CPU load | Minimal overhead, fast firing |
| Good for bouncing rockets | Great for straight/fast bullets |

So, for fast-firing weapons (like rifles, lasers), the buffer is better.

## 🧱 What Is a Struct?

In C#, a **struct** is a lightweight container for grouping data.

Example:
```csharp
public struct ProjectileData
{
    public Vector3 Position;
    public Vector3 Direction;
    public int Tick;
}
```

- It groups the **fire information** of a projectile into one piece.
- It's more memory-efficient than classes and ideal for small data like projectiles.

## 🌐 What Is a `NetworkStruct`?

Fusion extends normal C# structs with networking support using the `INetworkStruct` interface:
```csharp
private struct ProjectileData : INetworkStruct
{
    public int FireTick;
    public Vector3 FirePosition;
    public Vector3 FireVelocity;
}
```

What does this mean?
- Fusion can automatically **serialize and sync** this struct.
- It works with `NetworkArray<T>` to create a buffer across the network.
- Clients can read the same data and draw bullets accurately.

## 🔄 How It Works — Step by Step

### 🔫 Firing a Projectile

1. You press fire.
2. Your client uses `LagCompensation.Raycast` to check for hits **based on the past state**.
3. Whether hit or not, a new `ProjectileData` entry is written to the **NetworkArray** (the buffer).
4. A counter `_fireCount` is incremented.

```csharp
_fireCount++;
_projectileBuffer.Set(_fireCount % _projectileBuffer.Length, new ProjectileData {
    FireTick = Runner.Tick,
    FirePosition = muzzle.position,
    FireVelocity = muzzle.forward * speed
});
```

### 👀 Rendering Projectiles (on all clients)

In the `Render()` method:

1. Check if new projectiles were fired since last render.
2. For each new entry, **spawn visual effects** locally:
   - Tracer
   - Trail renderer
   - Impact FX
3. Position the projectile based on:
```csharp
position = FirePosition + FireVelocity * timeSinceFired
```

This lets each client **predict the path** without needing real-time updates.

### 🧠 Tick Math: Time Calculation

- Fusion runs in ticks (e.g., 60 ticks/sec).
- Each projectile records its `FireTick`.
- To calculate how far the projectile should have traveled:
```csharp
float time = (currentRenderTick - FireTick) * Runner.DeltaTime;
Vector3 position = FirePosition + FireVelocity * time;
```

Fusion supports both:
- `Runner.LocalRenderTime` for your own projectiles
- `Runner.RemoteRenderTime` for other players' projectiles

## ✅ Why This Works So Well

- ✅ No need to spawn or sync network objects per projectile
- ✅ Extremely low bandwidth: only fire data sent
- ✅ No spawn delay — clients can render instantly from buffer
- ✅ Scales well to many players and projectiles
- ✅ Allows deterministic rendering and hit logic

## ⚠️ Limitations

- ❌ Can’t use real physics (e.g., bouncing)
- ❌ Projectiles can’t live longer than the buffer size or owner (unless handled)
- ❌ Requires manual hit detection/resolution logic

## 🧪 Key Fusion Components Used

| Feature | What It Does |
|--------|---------------|
| `INetworkStruct` | Enables syncing a custom struct over network |
| `NetworkArray<T>` | Creates a network-synced buffer of projectiles |
| `Runner.Tick` | Current simulation step |
| `Runner.DeltaTime` | Time between ticks |
| `LagCompensation.Raycast` | Hit detection that works across tick history |
| `Runner.LocalRenderTime` / `RemoteRenderTime` | Helps sync visuals across latency |

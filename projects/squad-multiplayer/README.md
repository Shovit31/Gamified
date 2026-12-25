# Squad Multiplayer Prototype

An original multiplayer game prototype built around squad orders and cooperative control of contested districts. This is a new project: it does not include the Freedom Fighters game, its executable, source code, characters, maps, art, audio, or extracted assets.

## Research choice

Use [yeager/openfreedomfighters](https://github.com/yeager/openfreedomfighters) as a *study reference* for clean-room boundaries and native reimplementation structure. Do not copy its code. Use [minexew/Freedom](https://github.com/minexew/Freedom) only as a separate reference for public format research. Neither is a ready-made multiplayer game base.

## First playable target

- Two human players in one small original test arena.
- Each player controls one original leader character.
- Each player can issue simple follow, hold, and move orders to a small AI squad.
- Capture points change team ownership and score.
- Server-authoritative match state; clients send input/order requests and receive snapshots.
- Placeholder geometry and generated original labels only.

## Technical phases

1. Select engine and networking stack; document the choice.
2. Build a local single-player arena simulation with data-driven squad orders.
3. Add a listen-server authoritative protocol and two local clients.
4. Add capture-point scoring, reconnect handling, and basic latency testing.
5. Replace placeholders with original art, animation, sound, and writing.

## Non-goals

- Importing or patching Freedom Fighters binaries.
- Reproducing its characters, levels, dialogue, or distinctive presentation.
- Extracting or redistributing retail assets.
- Depending on another project's code until its license is reviewed.

## Next decision

Choose an engine (Godot, Unity, or Unreal) and target platform. Then implement the smallest original two-player test arena on a feature branch.

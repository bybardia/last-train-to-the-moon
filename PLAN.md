# LAST TRAIN TO THE MOON

## Scenes
1. Fade up on Moon Station, the twin moons, the 23:59 board and the floating PayBox.
2. Ask for a drink, follow the agent to the vending machine, approve or decline, then collect the drink.
3. Hear the chime, watch the train brake and board through the lit doors.

## Original Act 1 plan
1. Build the single-file Three.js scene with procedural signs, sky, station, skyline, train and companion. Batch repeated geometry and keep bloom light.
2. Add walking, collision, mouse look, scripted chat, simulated passkeys, a daily budget and synthesized audio.
3. Drive the same actions from a roughly 25-second cinematic camera path. Add the opening, ending and replay controls.
4. Run the experience, capture and critique screenshots, revise twice, then check the interactive and cinematic flows, loading and performance.

## Extension milestones
1. **The ride to the Moon** — keep the first-person camera and companion inside one walkable carriage. Close the doors, move the world past the windows, climb after six seconds and glide through pooled clouds, particles and growing twin moons. Add the sound transition and cinematic ride through roughly second 40.
2. **Moon City Station** — link the end of the flight to a smooth descent and braking sequence. Clone and recolor the original station, add the illuminated railway, distant towers, Earth and signs, then allow the player to step onto the enclosed platform.
3. **Exit fare and finale** — add ticket gates and reuse the agent, passkey and budget for the 2.00 USDC fare. Walk through a paid gate to reveal the welcome title and original replay card. Finish the cinematic tour in under a minute.
4. **Playtest and polish** — capture the interior, lift-off, flight, landing, skyline and payment. Review and improve the shots, test collision, approvals, budget, replay and cinematic timing, and measure performance.

Keep all runtime code in index.html. Preserve Act 1, use emissive materials and instancing, and keep the existing bloom pipeline. Commit each milestone locally.

## Extension playtest

- The interactive ride lifts off six seconds after boarding. The moon approach lasts another 27 seconds, followed by descent and disembarkation. The exit uses the lane nearest the player when the agent asks about the fare.
- Checked both routes through the gate. Coffee plus the fare totals $3.50. Coffee and juice trigger a limit increase before the fare. Declining kept spending at $3.50, and approving on retry brought it to $5.50.
- Checked switching out of cinema during flight and during a fare request. Replay restores the original platform and $5.00 limit.
- A full cinematic run in headless Edge at 1920 × 1080 reached the end card in 59.5 seconds. The animation callback averaged 136 FPS on the test Radeon GPU, with 95% of frame intervals at or below 13.7 ms and a longest interval of 62.5 ms.

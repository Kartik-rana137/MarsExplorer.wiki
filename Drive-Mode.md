# Drive Mode

Drive mode puts the crew's **pressurised rover** (their base camp and shelter) on the real ground in 3D, so you can drive it like a racing game and park it where base camp should be. It is not just for show: it uses **real Mars gravity**, and that is what makes it handle like a racing car on ice.

![Drive mode: the base rover sliding sideways at 27 km/h with a dust trail behind it, the speedometer reading "Drifting", and panels showing the Mars gravity, the rover's mass and its grip](https://raw.githubusercontent.com/Kartik-rana137/MarsExplorer/main/docs/drive-mode.png)

## Starting and ending

- Press the **Drive the rover** chip, or click the base camp pin and choose *Drive the rover in 3D*.
- The panel steps aside, the map's own mouse and keyboard controls are switched off, and a **Ready – Set – Go!** countdown runs (about a second, on real time so a slow computer still gets to drive).
- **Enter** parks the rover. Base camp moves to the rover's position and the walk is replanned from there.
- **Esc** cancels. Base camp stays where it was.

The rover can only be parked when it is **on the ground**, **nearly stopped** (under 1 m/s) and on ground **no steeper than the crew's slope limit** (20° by default), so the crew can step out safely. Otherwise a message says why: *Land first*, *Stop to park* or *Too steep to park (24°)*.

## Controls

| Key | Does |
|---|---|
| W or ↑ | Accelerate |
| S or ↓ | Brake; once stopped, reverse (slowly) |
| A / D or ← / → | Steer. Front and rear axles both turn, which halves the turning circle |
| Space | Handbrake, for sliding turns |
| Enter | Park here and make it base camp |
| Esc | Cancel |
| C | Switch between the chase view and a higher view |
| M | Sound on or off |

On a touch screen, on-screen pads appear instead.

## The dashboard

- **Speedometer** from 0 to 45 km/h, with what the tyres are doing: **Grip**, **Drifting** (sliding sideways), **Airborne** (with the time in the air), **Sliding** (down a slope too steep to hold), **Speed limit**, or **Reverse**.
- **Left**: ground slope under the rover, compass heading, height, longest jump so far, distance driven and time.
- **Right, "Why it slides"**: Mars gravity, the rover's mass, what it weighs on Mars in Earth terms, and the most grip its tyres have, compared with Earth.
- **Messages**: "Big air! 0.7 s off the ground" after a jump longer than 0.6 s; "Hard landing" above 3 m/s; "Edge of the mapped area".

## The rover

The base rover is an estimate for a crew of three, scaled up from NASA's **Space Exploration Vehicle** concept (two crew, commonly listed at about 3,000 kg) and given a storm shelter. The numbers live in `backend/app/site.py` and reach the page through `/api/site` (see [API Reference](API-Reference#get-apisite)).

| Part | Mass | Basis |
|---|---|---|
| Chassis, six wheels, suspension and hub motors | 1,500 kg | About half of the SEV's 3,000 kg, made sturdier for a third person |
| Pressurised cabin for three, with three suitports | 1,600 kg | SEV-style cabin, lengthened for a third seat and bunk |
| Batteries for a three-day traverse | 900 kg | Assumed |
| Life support, heating and cooling, computers and radios | 600 kg | Assumed |
| Water wall round the bunks, used as a solar-storm shelter | 500 kg | Assumed; doubles as drinking water |
| Crew of three | 240 kg | 80 kg each |
| Three spacesuits | 375 kg | Assumed 125 kg each |
| Food, water, oxygen and rock samples | 200 kg | Assumed, three days for three people |
| **Total** | **5,915 kg** | Weighs as much on Mars as 2,249 kg on Earth |

| Property | Value |
|---|---|
| Size | 6.0 m long, 3.0 m wide, 3.2 m tall |
| Wheelbase, track, wheel radius | 3.8 m, 2.8 m, 0.6 m |
| Suspension travel | 0.35 m |
| Motors | Six 10 kW hub motors: 60 kW in all, at most 15,000 N of drive force |
| Top speed | 12.5 m/s (45 km/h), electronically limited; 3 m/s in reverse |
| Steering | Up to 28° at standstill, front and rear |
| Tyre grip (friction coefficient) | 0.6, on firm, dusty bedrock |
| Rolling resistance | 0.06 of the rover's weight |
| Drag area | 7.0 m² (drag coefficient about 0.9 times a 3.0 × 2.6 m front) |

The 45 km/h limit is faster than pressurised rover concepts plan (10 to 20 km/h), for the game.

## Why Mars makes it a racing game

Tyres can push only as hard as the weight pressing them down allows. Mars gravity is **3.73 m/s²**, 38 % of Earth's ([NASA Mars fact sheet](https://nssdc.gsfc.nasa.gov/planetary/factsheet/marsfact.html)), so the grip is 38 % of Earth's too, while the rover's mass, and so its momentum, is unchanged:

| | Mars | Earth |
|---|---|---|
| Most grip (0.6 × g) | **2.2 m/s²** | 5.9 m/s² |
| Braking from 43 km/h | **about 29 m** | about 11 m |
| Driving off a plateau edge that drops at 1 in 2, at 43 km/h | **airborne for over half a second** | stays on the ground |
| Steepest slope the parking brake holds | 31° | 31° (grip and the downhill pull both scale with g) |

Getting from 0 to 45 km/h takes about 11 seconds on Mars: grip limits the first few metres, then the motors' power.

The air is about 1.3 % as dense as Earth's (0.016 kg/m³), so drag barely matters.

## The physics

*Code: `frontend/src/rover-physics.ts`. No drawing code, so it can be tested on its own.*

The rover is a rigid body moving over the same **4 m elevation grid** the planner uses, sampled smoothly between cell centres. Every force is a real one. The simulation runs in fixed steps of **1/120 s**, however fast the screen redraws.

### Ground contact

The ground under the rover is the average height at its four outer wheel positions (wheelbase × track), which acts like suspension smoothing small bumps. The same four points give the slope **along** and **across** the rover, used for gravity and for tilting the drawn body.

### Forces, each step

1. **Gravity along the slope** pushes the rover downhill: `g × gradient / (1 + gradient²)`.
2. **Drag**: `½ × air density × drag area × speed² / mass`.
3. **Steering**. The steering angle moves towards the target at a rack speed (2.2 rad/s; 3.5 rad/s when centring). The available angle shrinks with speed: `28° / (1 + speed / 5 m/s)`. With all-wheel steering, the turn rate is `speed × 2 tan(angle) / wheelbase`. The heading may swing a little faster than grip allows (that is what a slide feels like): up to 1.3 × grip / speed, or 2.4 × with the handbrake.
4. **Rolling resistance**: 0.06 × g × cos(slope), always slowing, never pushing backwards.
5. **What the driver asks for**:
   - *Throttle* ramps in over about 0.2 s. Motor force is `min(15,000 N, 60,000 W / speed)`: force-limited when slow, power-limited when fast.
   - *Brake* decelerates at up to the full grip; once stopped, holding S reverses at half power up to 3 m/s.
   - *Coasting*: the motors recover a little energy (0.25 m/s² of slowing), and below 0.4 m/s the parking brake holds the rover still.
   - *Speed limiter*: above 45 km/h downhill, it brakes back to the limit.
   - *Handbrake*: locks the wheels (slowing at 0.6 × grip) and cuts their sideways grip to 30 %.
6. **The tyres try to stop all sideways sliding.**

### The friction circle

The tyres can change the rover's speed by at most **grip × cos(slope)** per second in any combination of accelerating, braking and turning:

```
grip   = 0.6 × g × cos(slope)                    (most the tyres can push, m/s²)
budget = grip × cos(slope) × time step           (horizontal part of that grip)
demand = √((forward change / budget)² + (sideways change / side budget)²)
if demand > 1: scale both changes down by demand  → the rover slides
```

Grip acts along the ground, so on a slope only cos(slope) of it works horizontally. With gravity pulling at `g × sin × cos`, the rover then slides exactly when the slope is steeper than tan⁻¹(0.6) = 31°, as a real vehicle would.

### Leaving the ground

The ground can push the rover up but cannot pull it down. Each step the body's height follows a free-fall arc under Mars gravity; if the ground under it is higher, the rover is carried along the ground. Where the ground drops away faster than gravity pulls, the body keeps flying while the wheels hang on the suspension. Once the gap is more than the **0.35 m of suspension travel** (and the rover is moving faster than 2 m/s), it is **airborne**. In the air only gravity and drag act. On landing, the vertical speed is the impact; above 3 m/s it is a hard landing that scrubs off 15 % of the speed and shakes the camera.

### Edges

The rover cannot leave the mapped area: it is held 8 m inside the edge and bounces gently off it.

### What the dashboard calls it

| State | When |
|---|---|
| Sliding | The slope is steeper than the grip can hold, and the tyres are sliding or the rover is coasting |
| Drifting | Faster than 3 m/s and sliding sideways at more than 6° |
| Speed limit | At top speed with the throttle on |
| Airborne | Off the ground |
| Grip | Otherwise |

## Drawing it

*Code: `frontend/src/drive.ts`, loaded only the first time drive mode is used (about 150 KB compressed).*

- **The 3D map stays.** The rover is drawn into the same MapLibre map as the planner, through a *custom layer* that renders with **three.js** into the map's own WebGL context and uses the map's camera matrix. So the rover sits on exactly the ground the map draws, imagery and all.
- **Height on the map.** The rover is placed at the height the map itself draws there (`queryTerrainElevation`), which already includes the 1.5 × relief stretch. Its drawn pitch and roll use the stretched slope, so it lies flat on the drawn ground. The physics always uses the true heights.
- **The model** is built from simple shapes in code (no model files): white cabin with a bubble window and orange stripe, three suitports with suits docked, solar panel, mast and dish, lights, and six wheels that steer, spin and follow the ground on their suspension.
- **Dust** is a cloud of particles kicked up by the wheels, more when sliding, accelerating hard or landing. Each grain flies on a ballistic arc under Mars gravity, slowed a little by the thin air, so it hangs longer than it would on Earth.
- **Chase camera**: behind the rover at a steep pitch (74°), pulling back as speed rises; *C* switches to a higher view (60°). It shakes on hard landings.
- **Sound** is generated live with the Web Audio API (no audio files): a motor whine that rises with speed and throttle, and the crunch of tyres on rock.

## The elevation grid

The physics needs the whole elevation grid in the browser. The backend serves it once at `/api/terrain/heights.bin` (about 1.7 MB), described by `elevation_grid` in `/api/site`:

- **Packing**: unsigned 16-bit integers, little-endian, row by row from the north-west corner, gzip-compressed (sent with `Content-Encoding: gzip`, so the browser unpacks it).
- **Heights**: `height_m = offset_m + value × step_m`. The step is the finest that keeps the area's height range within 16 bits: **2 cm** here.
- The page decodes it into a `Float32Array` once (`TerrainGrid.decode`) and keeps it for later drives.

## Tests

`frontend/tests/rover-physics.test.ts` checks the physics on made-up ground where the right answer is known. Each Mars result is compared with the same rover under **Earth gravity**, so the effect of gravity is tested, not assumed. Run with `npm test` in `frontend` (Node.js 23.6 or newer runs the TypeScript directly).

| Test | Checks |
|---|---|
| Grid decoding | Packed values decode to heights, sampled correctly between cell centres |
| Braking | From 12 m/s: about 29.3 m on Mars, 11.1 m on Earth (`v² / 2(μ + rolling)g`) |
| Acceleration | Grip-limited at first (about 2 m/s after 1 s), then the limiter holds 12.5 m/s |
| Parking on slopes | Holds on a 0.4 gradient (22°); slides on 0.8 (39°), steeper than tan⁻¹(0.6) |
| Jumps | Off a plateau edge at 12 m/s, airborne for over 0.5 s on Mars, never on Earth |
| Cornering | A turn needing 4 m/s² of grip slides on Mars (2.2 available) and holds on Earth (5.9) |
| Edges | The rover cannot leave the mapped area |

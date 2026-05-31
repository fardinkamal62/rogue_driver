# Rogue Driver Mod — ETS2

**Version:** alpha 1.0

**Author:** Fardin Kamal

**Game:** Euro Truck Simulator 2 (1.53 – 1.58)  

**Type:** AI Traffic Behavior Mod

---

## What It Does

Makes AI traffic drive like real rogue drivers. Every vehicle on the road becomes aggressive, reckless, and unpredictable — turning routine highway driving into a chaotic experience.

### Behaviors (working)

| Behavior | How It Works |
|----------|-------------|
| Tailgating | AI follows inches from your bumper (2–4 ft behind) |
| Speeding | AI drives 50–100% over the speed limit |
| No indicators | Lane changes happen with zero turn signals |
| Hard braking | AI slams brakes abruptly in front of you |
| Aggressive overtaking | Frequent, risky lane changes and passing |
| Honking | AI honks quickly when blocked or frustrated |
| High-beam flashing | AI flashes brights at you when tailgating or being overtaken |
| Reckless lane weaving | Sudden lane changes with minimal distance |
| Intersection rushing | AI barely stops at crossings, accelerates hard |
| Road rage | AI revives faster after crashes, gets back on your tail |

### Behaviors (limited)

| Behavior | Why |
|----------|-----|
| No lights at night | Tried via `ai_low_visibility_bias` — attribute removed in 1.58. Needs alternative approach |
| Running red lights | No direct attribute exists in SCS traffic_data. Handled via reduced stop distance + impatience |

### Road Rage Events

5 custom random road events using SCS's built-in event system:

- **Brake Check** — car overtakes then hard-brakes in front
- **Tailgate Rage** — car follows inches behind, aggressive
- **Road Blocker** — car swerves, blocks lanes
- **Intersection Incident** — near-miss at junctions
- **Night Drifter** — (time-triggered) no lights, swerving

*Note: Events reuse SCS accident cutscenes (no custom 3D models). They appear as standard random road events with rogue driver names.*

---

## Installation

### Local (manual)
```bash
# Option 1: Use the ZIP file directly
cp rogue_driver.zip ~/Documents/Euro\ Truck\ Simulator\ 2/mod/

# Option 2: Use loose files (create a ZIP with Store compression)
cd rogue_driver
zip -0 -r ../rogue_driver.zip .
```

Then enable **Rogue Driver Mod** in ETS2 Mod Manager (set high priority).

---

## File Structure

```
rogue_driver/
├── manifest.sii                                    # Mod metadata
├── def/
│   ├── traffic_data.sii                            # Core AI behavior override
│   └── world/
│       └── journey_road_event.rogue_driver.sii     # 5 road rage events
```

### `def/traffic_data.sii` — Key Parameters

| Parameter | Value | Effect |
|-----------|-------|--------|
| `ai_safety_modifier` | -1.0 | Minimum safety — aggressive braking, close spacing |
| `ai_patience_modifier` | -1.0 | Minimum patience — frequent overtaking, horn |
| `ai_spacing_time` | (0.1, 0.5) | Extremely tight following distance |
| `ai_speed_coef_preferred` | (1.5, 2.0) | 50–100% over speed limit |
| `ai_horn_delay` | (0.2, 1.0) | Honks almost instantly |
| `ai_blinker_time` | (0.0, 0.1) | Effectively zero indicator usage |
| `ai_overtake_time` | 2.0 | Very quick overtaking maneuvers |
| `ai_cross_priority_wait_time` | (0.2, 0.5) | Barely waits at crossings |

Full attribute list with descriptions is in the file itself.

---

## Compatibility

- ✅ Works with **any map or DLC** — only overrides AI behavior, no map changes
- ✅ Works with **vehicle traffic packs** (Jazzycat, TrafficManiac, etc.) — doesn't touch vehicle definitions, only AI rules
- ❌ **Incompatible with other traffic behavior mods** — only one mod can override `def/traffic_data.sii`
- ✅ Works in **Convoy** (multiplayer)

---

## Changelog

### alpha 1.0
- Initial release
- Aggressive AI tailgating, speeding, no indicators, hard braking
- Quick horn and high-beam flash responses
- 5 random road rage events (SCS event system)
- 200 max vehicle count (increased from default 50)
- Tested on ETS2 1.58

---

## Known Issues

- **No lights at night** — the `ai_low_visibility_bias` attribute was removed in ETS2 1.58. Looking for alternative approach.
- **Road events** may not trigger as frequently as expected — they're tied to SCS's random event spawn system which has additional constraints (road curvature, lane count, etc.)
- ZIP must be packaged with **Store (no compression)** method — standard ZIP compression may fail to load

---

## Building from Source

```bash
git clone https://github.com/fardinkamal62/rogue_driver.git
cd rogue_driver
zip -0 -r ../rogue_driver.zip .
```

---

## License

Free to use, modify, and share. Credit appreciated but not required.

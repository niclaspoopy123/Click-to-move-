# Advanced Click-to-Move System with Physics-Based Steering Behaviors

Version 5.0 - Physics-Based Steering Behaviors

## Overview

This Roblox script provides an advanced click-to-move system that uses **physics-based steering behaviors** for more dynamic and natural character movement. Instead of traditional pathfinding with waypoints, the character uses continuous force application with three core steering behaviors:

1. **Seek Behavior** - Applies forces to move towards the target
2. **Arrival Behavior** - Smoothly slows down as approaching the target
3. **Obstacle Avoidance** - Uses raycasting to detect and steer around obstacles

## Features

- ✨ **Physics-based movement** - Smooth, dynamic motion using forces
- 🎯 **Arrival behavior** - Intelligent slowdown near targets for smooth stops
- 🚧 **Obstacle avoidance** - Multi-ray casting for intelligent steering around obstacles
- 📱 **Mobile support** - Touch and swipe detection
- 🎨 **Visual feedback** - Beam indicator from player to destination
- 🔄 **Real-time updates** - Frame-by-frame steering calculations
- 💫 **Natural movement** - Feels more organic than waypoint-based pathfinding

## Installation

1. Open your Roblox Studio project
2. Navigate to: `StarterPlayer > StarterPlayerScripts`
3. Create a new `LocalScript`
4. Copy the contents of the `Main` file into the script
5. The script will initialize automatically when a player joins

## How It Works

### Steering Behaviors

#### 1. Seek Behavior
```lua
-- Calculates force to move directly towards target at maximum speed
desired_velocity = (target - position).Unit * MAX_SPEED
steering_force = desired_velocity - current_velocity
```

#### 2. Arrival Behavior
```lua
-- Slows down proportionally when within ARRIVAL_RADIUS
if distance < ARRIVAL_RADIUS then
    desired_speed = MAX_SPEED * (distance / ARRIVAL_RADIUS)
end
```

#### 3. Obstacle Avoidance
```lua
-- Casts 5 rays in a cone ahead (60-degree spread)
-- Applies perpendicular force away from detected obstacles
-- Stronger avoidance for closer obstacles
```

### Movement Flow

1. **Click Detection** - Player clicks on terrain
2. **Target Set** - System stores target position and creates visual beam
3. **Physics Update** - Every frame (via `RunService.Heartbeat`):
   - Calculate distance to target
   - Compute arrival force (includes seeking)
   - Compute obstacle avoidance force (via raycasting)
   - Combine forces and clamp to MAX_FORCE
   - Apply velocity via BodyVelocity
   - Rotate character to face movement direction
4. **Arrival** - When within STOP_RADIUS, stop movement and fade beam

## Configuration

All behavior parameters can be adjusted in the `CONFIG` table:

### Movement Parameters
```lua
MAX_SPEED = 16              -- Maximum movement speed (studs/second)
MAX_FORCE = 50              -- Maximum steering force
ARRIVAL_RADIUS = 10         -- Distance to start slowing down
STOP_RADIUS = 2             -- Distance to stop completely
```

### Obstacle Avoidance Parameters
```lua
OBSTACLE_DETECTION_DISTANCE = 8  -- How far ahead to check
OBSTACLE_AVOIDANCE_FORCE = 30    -- Force applied to avoid obstacles
RAY_COUNT = 5                    -- Number of detection rays
RAY_SPREAD_ANGLE = 60            -- Cone angle (degrees)
```

### Visual Parameters
```lua
LINE_ENABLED = true
LINE_COLOR = ColorSequence.new(Color3.fromRGB(255, 255, 0))
LINE_WIDTH_START = 0.3
LINE_WIDTH_END = 0.1
LINE_FADE_OUT_ON_ARRIVAL = true
LINE_FADE_TIME = 0.5
```

### Input Parameters
```lua
SWIPE_THRESHOLD_PIXELS = 25
TAP_MAX_DURATION_SECONDS = 0.5
INTERACTION_TAG = "Interactable"
```

## Advanced Usage

### Tuning Movement Feel

**For faster, more responsive movement:**
- Increase `MAX_SPEED` (16 → 20)
- Increase `MAX_FORCE` (50 → 70)
- Decrease `ARRIVAL_RADIUS` (10 → 6)

**For smoother, more careful movement:**
- Decrease `MAX_SPEED` (16 → 12)
- Decrease `MAX_FORCE` (50 → 35)
- Increase `ARRIVAL_RADIUS` (10 → 15)

**For better obstacle avoidance:**
- Increase `RAY_COUNT` (5 → 7)
- Increase `OBSTACLE_DETECTION_DISTANCE` (8 → 12)
- Increase `OBSTACLE_AVOIDANCE_FORCE` (30 → 40)
- Widen `RAY_SPREAD_ANGLE` (60 → 80)

### Adding Interactable Objects

Tag any part with "Interactable" using CollectionService:
```lua
local CollectionService = game:GetService("CollectionService")
CollectionService:AddTag(myPart, "Interactable")
```

When clicked, the `handleInteraction()` function is called instead of navigation.

## Technical Details

### Physics Implementation

The system uses a `BodyVelocity` instance attached to the character's `HumanoidRootPart` to apply forces:

```lua
bodyVelocity = Instance.new("BodyVelocity")
bodyVelocity.MaxForce = Vector3.new(50000, 0, 50000)  -- Strong XZ, no Y
bodyVelocity.Parent = rootPart
```

This allows physics-based movement while letting Roblox's physics handle gravity and collisions.

### Raycasting for Obstacles

The system casts multiple rays in a cone ahead:
- Origin: 2 studs above character position
- Direction: Spread across 60-degree cone
- Filter: Excludes character and destination marker

When obstacles are detected:
- Calculate distance to obstacle
- Compute avoidance strength (closer = stronger)
- Apply perpendicular force away from obstacle

### Force Combination

Forces are combined additively, then clamped:
```lua
total_force = arrival_force + avoidance_force
total_force = clamp(total_force, MAX_FORCE)
```

This ensures obstacles can override arrival behavior when necessary.

## Differences from Previous Version

### Version 4.0 (PathfindingService)
- ❌ Waypoint-based movement
- ❌ Discrete path segments
- ❌ Hard stops at waypoints
- ❌ No obstacle avoidance during movement
- ❌ Can't adjust path dynamically

### Version 5.0 (Physics-Based Steering)
- ✅ Continuous force-based movement
- ✅ Smooth velocity transitions
- ✅ Gradual slowdown on arrival
- ✅ Real-time obstacle avoidance
- ✅ Dynamic path adjustment

## Troubleshooting

### Character doesn't move
- Check that `BodyVelocity` is properly attached to `HumanoidRootPart`
- Verify `MAX_FORCE` is sufficient (try increasing to 70)
- Ensure `MAX_SPEED` is greater than 0

### Character overshoots target
- Increase `ARRIVAL_RADIUS` for earlier slowdown
- Increase `STOP_RADIUS` for larger stop zone
- Decrease `MAX_FORCE` for gentler acceleration

### Character doesn't avoid obstacles
- Increase `OBSTACLE_DETECTION_DISTANCE` to look further ahead
- Increase `RAY_COUNT` for better coverage
- Increase `OBSTACLE_AVOIDANCE_FORCE` for stronger steering
- Check that obstacles have collision enabled

### Jittery movement
- The system uses `RunService.Heartbeat` which runs every frame
- Reduce `MAX_FORCE` for smoother acceleration
- Increase `ARRIVAL_RADIUS` for gentler approach

## Performance Notes

- **Raycasting**: 5 rays per frame (configurable)
- **Update Rate**: Every frame via `RunService.Heartbeat`
- **Physics**: Minimal overhead - single `BodyVelocity` instance

The system is designed to be lightweight and efficient for typical Roblox games.

## License

This script is provided as-is for use in Roblox games. Feel free to modify and extend it for your projects.

## Credits

- Original Author: GitHub Copilot
- Version: 5.0 - Physics-Based Steering Behaviors
- Inspired by Craig Reynolds' steering behaviors research

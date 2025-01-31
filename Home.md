# MuchachoHitbox Tutorial

## Introduction

MuchachoHitbox is a module that simplifies hitbox creation and management in Roblox. It allows developers to create hitboxes that follow objects, detect collisions, and even predict movement. This tutorial will cover the fundamentals, usage examples, and advanced cases such as stopping a hitbox from another script.

---

## Getting started
To use the MuchachoHitbox module, you first need to require it in your script.

```lua
local module = require(game.ServerStorage.MuchachoHitbox)
```

### Creating a hitbox
You can create a hitbox using the CreateHitbox function.

```lua
local hitbox = module.CreateHitbox()
hitbox.Size = Vector3.new(10, 10, 10)
```

Set the CFrame to wherever you want.
```lua
hitbox.CFrame = CFrame.new(0,0,0)
```

And yes you can make the hitbox follow an instance by setting the CFrame to an instance.
```lua
hitbox.CFrame = workspace.Part
```

### Hit Detection
You can use .Touched as an event listener for hitbox hits.

```lua
hitbox.Touched:Connect(function(hit, humanoid)
 print(hit)
 humanoid:TakeDamage(10)
end)
```

### Starting and stopping the hitbox
You can start the hitbox using :Start and stop the hitbox using :Stop.
```lua
hitbox:Start()
task.wait(1)
hitbox:Stop()
```

### Example code
```lua
local module = require(game.ServerStorage.MuchachoHitbox)

local hitbox = module.CreateHitbox()
hitbox.Size = Vector3.new(10,10,10)
hitbox.CFrame = workspace.Part

hitbox.Touched:Connect(function(hit, hum)
    print(hit)
    hum:TakeDamage(10)
end)

hitbox:Start()
```

This example creates a hitbox attached to a `Part`.

---

## Understanding CFrame Behavior

- If `CFrame` is a `CFrame` value, the hitbox stays at that position.
- If `CFrame` is an instance, the hitbox follows that instance dynamically.

---

## Detection Modes
The MuchachoHitbox module supports several detection modes that dictate how the hitbox interacts with touching parts. Here are the available modes:

| Detection Mode    | Description |
| ----------------  | ----------------------------------- |
| Default           | Checks if a humanoid exists when this hitbox touches a part. The hitbox will not return humanoids it has already hit for the duration it's active. |
| HitParts          | Returns every hit part, regardless of whether it has a humanoid or not. You will need to check manually for humanoids, and it will not return parts it has already hit. |
| HitOnce           | The hitbox will stop as soon as it detects a humanoid, ensuring it only registers one hit. |
| ConstantDetection | Similar to the default mode but without a hitlist or debounce, allowing for continuous detection. |

Example of Setting Detection Mode

```lua
local hitbox = module.CreateHitbox()
hitbox.DetectionMode = "HitOnce"
hitbox:Start()
```
---

## Overlap Parameters
The OverlapParams property allows you to filter out certain parts when the hitbox is in contact with them. You can create a custom OverlapParams object to specify which parts should be included or excluded from detection.

```lua
local OverlapParams = OverlapParams.new()
OverlapParams.FilterType = Enum.RaycastFilterType.Whitelist -- or Blacklist
OverlapParams.FilterDescendantsInstances = {workspace.EnemyPart} -- Specify which parts to include or exclude

local hitbox = module.CreateHitbox()
hitbox.OverlapParams = OverlapParams
hitbox:Start()
Custom Shapes
The MuchachoHitbox module allows for the creation of hitboxes with custom shapes. By default, hitboxes can be either a block or a ball, but you can customize these shapes to better fit your game mechanics.
```

---

## Available Shapes
Block: The default rectangular shape, defined by a Vector3 size.
Ball: A spherical shape, defined by a single number for the radius.
Example of Creating a Custom Shape
To set a custom shape, you can use the Shape property of the hitbox

```lua
local hitbox = module.CreateHitbox()
hitbox.Shape = Enum.PartType.Ball -- Change to a ball shape
hitbox.Size = 5 -- Radius for the ball shape
hitbox.CFrame = workspace.Part.CFrame
hitbox:Start()
```

---

## Velocity Prediction
The MuchachoHitbox module supports velocity prediction, allowing hitboxes to anticipate the movement of their target based on their velocity. This feature is particularly useful for creating responsive combat mechanics where players or objects are moving quickly.

Important Note
Velocity prediction only works when the CFrame property is set to an instance (like a part). If you set it to a static CFrame, velocity prediction will not function as intended.

Enabling Velocity Prediction
To enable velocity prediction, set the VelocityPrediction property to true. You can also specify the time frame for the prediction using the VelocityPredictionTime property.
```lua
local hitbox = module.CreateHitbox()
hitbox.Size = Vector3.new(10, 10, 10)

-- Set CFrame to a part for velocity prediction to work
hitbox.CFrame = workspace.Part

-- Enable velocity prediction
hitbox.VelocityPrediction = true
hitbox.VelocityPredictionTime = 0.2

hitbox.Touched:Connect(function(hit, hum)
    if hum then
        print(hit)
        hum:TakeDamage(10)
    end
end)

hitbox:Start()
```

---

## Finding and Stopping a Hitbox in Another Script

A hitbox has a unique **Key** that is automatically generated. However, you can also assign your own custom **Key** to maintain a structured naming pattern, making it easier to find specific hitboxes.

### Assigning a Custom Key

```lua
local module = require(game.ServerStorage.MuchachoHitbox)
local hitbox = module.CreateHitbox()
hitbox.Key = "player_attack_1234" -- Custom key for easy reference
hitbox:Start()
```

### Finding and Stopping a Hitbox

You can retrieve an active hitbox using `FindHitbox(Key)`, then stop it:

```lua
local module = require(game.ServerStorage.MuchachoHitbox)
local hitbox = module:FindHitbox("player_attack_1234")

if hitbox then
    hitbox:Stop()
end
```

Using a structured naming pattern for hitboxes (e.g., `"attack_" .. player.UserId`) allows for easy tracking and management.

---

## Basic Combat System Example

Below is a simple combat system using `MuchachoHitbox`.

```lua
local module = require(game.ServerStorage.MuchachoHitbox)

local function createHitboxForAttack(player, attackOrigin)
    local hitbox = module.CreateHitbox()
    hitbox.Size = Vector3.new(5,5,5)
    hitbox.CFrame = attackOrigin
    hitbox.Key = "attack_" .. player.UserId
    hitbox.DetectionMode = "HitOnce"
    
    hitbox.Touched:Connect(function(hit, hum)
        if hum and hum.Parent ~= player.Character then
            hum:TakeDamage(15)
        end
    end)

    hitbox:Start()
    task.wait(0.5) -- Duration of the attack
    hitbox:Stop()
end

-- Example usage when a player presses an attack button
local function onPlayerAttack(player)
    local character = player.Character
    if character then
        local attackOrigin = character.PrimaryPart.CFrame * CFrame.new(0, 0, -3)
        createHitboxForAttack(player, attackOrigin)
    end
end

-- Bind attack event (example: when a tool is activated)
local tool = script.Parent
tool.Activated:Connect(function()
    local player = game.Players:GetPlayerFromCharacter(tool.Parent)
    if player then
        onPlayerAttack(player)
    end
end)
```

This simple combat system creates a hitbox in front of the player's character when they attack, damaging enemies within range.

---

# Constructors

## HitboxModule.new()
Creates and returns a new Hitbox object.\
**Returns:** Hitbox object

# Functions

## HitboxModule:GetHitbox(key: string)
Retrieves an existing hitbox by its key.\
**Parameters:**
- key (string): Unique identifier of the hitbox
**Returns:** Hitbox object or nil if not found

# Hitbox Object

## Properties

### .Active: boolean
**Default:** false\
Controls hitbox detection state

### .Size: Vector3 | number
**Default:** Vector3.new(1, 1, 1)\
Sets hitbox dimensions. Uses Vector3 for Box shape, number for Sphere shape

### .CFrame: CFrame | Instance
**Default:** CFrame.new()\
Position and orientation of hitbox. Can be set to Instance to follow

### .Shape: Enum.PartType
**Default:** Enum.PartType.Block\
**Values:** 
- Enum.PartType.Block
- Enum.PartType.Ball
Defines hitbox collision shape

### .OverlapParams: OverlapParams
**Default:** OverlapParams.new()\
Configures collision filtering parameters

### .DetectionMode: string
**Default:** "Default"
**Values:**
- "Default": Checks if a humanoid exists when this hitbox touches a part. The hitbox will not return humanoids it has already hit for the duration it's active.
- "HitParts": Returns every hit part, regardless of whether it has a humanoid or not. You will need to check manually for humanoids, and it will not return parts it has already hit.
- "HitOnce": The hitbox will stop as soon as it detects a humanoid, ensuring it only registers one hit.
- "ConstantDetection": Similar to the default mode but without a hitlist or debounce, allowing for continuous detection.
Determines how hits are processed



### .Key: string
**Default:** [Auto-generated]\
Unique identifier for hitbox lookup

### .AutoDestroy: boolean
**Default:** true\
Controls automatic cleanup on Stop()

### .Visualizer: boolean
**Default:** true\
Toggles hitbox visualization

### .VisualizerColor: Color3
**Default:** Color3.new(255, 0, 0)\
Sets debug visualization color

### .VisualizerTransparency: number
**Default:** 0.8\
Sets debug visualization transparency

### .Offset: CFrame
**Default:** CFrame.new()\
Additional offset from CFrame position

### .PredictVelocity: boolean
**Default:** false\
Enables velocity-based position prediction

### .PredictionTime: number
**Default:** 0.1\
Time interval for velocity prediction

## Methods

### :Start()
Activates hitbox detection\
**Returns:** nil

### :Stop()
Deactivates hitbox detection\
**Returns:** nil

### :Destroy()
Completely removes hitbox and cleanup resources\
**Returns:** nil

## Events

### .Touched
Fires when hitbox detects valid collision
**Parameters:**
- hit: BasePart (collided part)\
- humanoid: Humanoid (Only with "Default" and "ConstantDetection" detection mode.)

### .TouchEnded
Fires when part exits hitbox collision
**Parameters:**
- part: BasePart (part that left collision)
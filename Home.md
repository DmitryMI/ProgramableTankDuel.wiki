Welcome to the ProgramableTankDuel wiki!

# **Lua API**

## **Global functions**

**float AngleDifference(float current, float target)** - calculates the closest difference between angles

**float GetClosestDirection(float targetAngle, float currentAngle, float zeroTolerance)** - calculates direction of closest rotation from current angle to target angle. (1 - clockwise, -1 - counter-clockwise, 0 - no rotation)

**float GetDirectionCoords(float srcX, float srcY, float tarX, float tarY)** - returns angle between two points

## **Global static classes**

[Tank](Tank_class) - Allows script to controll it's own tank

[BattleGround](BattleGround_class) - Provides the script with data about other objects

[Out](Out_class) - Can be used to print text messages to screen

## **Special data types**

[Obstacle](Obstacle_type) - base type for all objects

[VehicleInfo](VehicleInfo_type) - derived from Obstacle. Describes tanks or other mobile mechanical objects

[ReleasedShell](ReleasedShell_type) - derived from Obstacle. Describes flying shells
# **VehicleInfo**

## Public properties derived from Obstacle

**bool IsAlive {get;}** - true, if obstacle is not destroyed

**float X {get;}** - X coordinate of obstacle

**float Y {get;}** - Y coordinate of obstacle

**float Width {get;}** - width

**float Height {get;}** - height

**float Direction {get;}** - direction angle

## Public properties

**Color Color {get;}** - team color of vehicle

**float HP {get;}** - health points of this vehicle

## Public methods

**bool IsAlly(Color color)** - checks if this vehicle is allied to tanks with color 'color'

**bool IsAllyInfo(VehicleInfo other)** - checks if this vehicle is allied to 'other' vehicle
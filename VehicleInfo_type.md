# **VehicleInfo**

## Public properties derived from Obstacle


## Public properties

**bool IsAlive {get;}** - true, if vehivle is not destroyed

**Color Color {get;}** - team colo of vehicle

**bool IsAlly(Color color)** - checks if this vehicle is allied to tanks with color 'color'

**bool IsAllyInfo(VehicleInfo other)** - checks if this vehicle is allied to 'other' vehicle

**float HP {get;}** - health points of this vehicle
### **Tank class**
This class allows Lua script to controll the tank

**Public methods**

**void MoveForward()** - moves tank forward (towards body rotation) with maximum speed. Tank will stop at next frame, if function was not invoked again

**void MoveTo(float x, float y)** - makes the tank move to specified coordinates automatically (no need to call it per each frame)

**void FullStop()** - makes tank to stop immediately

**void SetTowerRotation(float finalAngle)** - starts to rotate tank's tower. This process is continuous and can not end on current frame

**float GetRotation()** - returns current rotation of tank's body

**float GetCooldown()** - returns seconds until tank will be able to shoot

**void Shoot()** - fires the shell. Shell will be spawned out of tank's cannon and will fly in current tower's direction

**float GetX()** - tank's X coordinate

**float GetY()** - tank's Y coordinate

**Color GetTeam()** - returns tank's team color
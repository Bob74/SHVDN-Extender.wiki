SE is the namespace used by SHVDN-Extender.
It contains classes interacting with various game aspects.

[Camera](https://github.com/Bob74/SHVDN-Extender/wiki/Camera)
---
```C#
Camera.Fade(System.Int32,System.Int32)
Camera.StartScreenEffect(SE.ScreenEffect)
Camera.StopScreenEffect(SE.ScreenEffect)
Camera.StopAllScreenEffect
```

[ScreenEffect](https://github.com/Bob74/SHVDN-Extender/wiki/ScreenEffect)
---
Enum containing all screen effects.

[InputGroups](https://github.com/Bob74/SHVDN-Extender/wiki/InputGroups)
---
Enum containing control's input groups.

[Phone](https://github.com/Bob74/SHVDN-Extender/wiki/Phone)
---
```C#
Phone.DestroyPhone(System.Int32)
Phone.GetPhoneSoundSet
```

[Player](https://github.com/Bob74/SHVDN-Extender/wiki/Player)
---
```C#
Player.GetCurrentCharacterID
Player.GetCurrentCharacterName(System.Boolean)
Player.AddCashToPlayer(System.Int32)
```

[Script](https://github.com/Bob74/SHVDN-Extender/wiki/Script)
---
```C#
Script.StartScript(System.String,System.Int32)
Script.TerminateScript(System.String)
```

[UI](https://github.com/Bob74/SHVDN-Extender/wiki/UI)
---
```C#
UI.WaitAndhideUI(System.Int32)
UI.DisplayHelpTextThisFrame(System.String)
UI.DrawNotification(System.String,System.Boolean)
UI.DrawNotification(System.String,System.String,System.String,System.String,System.Boolean)
UI.DrawText(System.String,System.Int32,System.Boolean,System.Single,System.Single,System.Single,System.Int32,System.Int32,System.Int32,System.Int32)
UI.DrawTexture(System.String,System.Int32,System.Single,System.Single,System.Boolean,System.Int32,System.Int32)
UI.DrawTexture(System.String,System.Int32,System.Single,System.Single,System.Drawing.Color,System.Boolean,System.Int32,System.Int32)
UI.GetSpriteCoordinatesFromFloat(System.Drawing.Image,System.Single,System.Single,System.Boolean)
```

[Vehicle](https://github.com/Bob74/SHVDN-Extender/wiki/Vehicle)
---
```C#
Vehicle.WheelsBones
Vehicle.GetRandomNumberPlate
Vehicle.GetModelName(GTA.Vehicle)
Vehicle.GetModelName(GTA.Native.VehicleHash)
Vehicle.GetVehicleFriendlyName(GTA.Vehicle,System.Boolean)
Vehicle.IsPlayerOfficialVehicle(GTA.Vehicle)
Vehicle.SpawnCopyVehicle(GTA.Math.Vector3,System.Single,GTA.Vehicle)
Vehicle.GetVehicleLivery2Count(GTA.Vehicle)
Vehicle.GetVehicleLivery2(GTA.Vehicle)
Vehicle.SetVehicleLivery2(GTA.Vehicle,System.Int32)
```

[Wheel](https://github.com/Bob74/SHVDN-Extender/wiki/Wheel)
---
Enum containing all vehicles wheels.

[World](https://github.com/Bob74/SHVDN-Extender/wiki/World)
---
```C#
World.RequestIpl(System.String)
World.DrawMarker(GTA.Math.Vector3)
World.DrawMarker(GTA.Math.Vector3,System.Drawing.Color)
World.DrawMarker(GTA.MarkerType,GTA.Math.Vector3,GTA.Math.Vector3)
World.DrawMarker(GTA.MarkerType,GTA.Math.Vector3,GTA.Math.Vector3,System.Drawing.Color)
```

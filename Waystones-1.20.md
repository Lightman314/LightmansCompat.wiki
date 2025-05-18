**IMPORTANT NOTES**
This is the guide for the 1.20.1 waystones compatbility. If you are using Minecraft 1.21 or newer, please see the 1.21+ guide [here](https://github.com/Lightman314/LightmansCompat/wiki/Waystones).

## Waystones Monetary Warp Cost
In 1.20, all warp pricing config options are contained within the `config/lcompat_waystones.txt` config file. Each option should be fairly self explanatory and have appropriate comments, but I'll give you a quick explanation here:

### Same-Dimension Warping
#### baseWarpCost
Type: [Money Value](https://github.com/Lightman314/LightmansCurrency/wiki/Money-Value-Arguments)

This config value defines the base warp cost of **all** waystone teleports within the same dimension.

#### distanceScaledCost & distancePerScaledCost
Type: [Money Value](https://github.com/Lightman314/LightmansCurrency/wiki/Money-Value-Arguments) & Double

These two config values determine the scaling price for the given teleport distance within the same dimension.

The resulting scaled price will be `price * (distance/distancePerScaledCost)`

Example: If you have the `distanceScaledCost` defined as 1g, and the `distancePerScaledCost` defined as 100, then the scaled price to warp 50m would be 5i (assuming the default exchange rate of 10i = 1g)

**Note:** The scaled warp cost will be added to the `baseWarpCost` value if it is properly defined.

### Cross-Dimension Warping

#### crossDimensionWarpCost
Type: [Money Value](https://github.com/Lightman314/LightmansCurrency/wiki/Money-Value-Arguments)

This config value determines the warp cost to teleport to a waystone in a different dimension

### Special Case Multipliers
#### warpPlateCostScale
Type: Double

This multiplier is applied after all other price calculations are done (but before the price limits), and is applied to any and all teleports done from a Warp Plate instead of a Waystone, etc.

#### globalWaystoneCostScale
Type: Double

This multiplier is applied after all other price calculations are done (but before the price limits), and is applied to any and all teleports where the target waystone is a Global Waystone

### Price Limits
#### minWarpCost
Type: [Money Value](https://github.com/Lightman314/LightmansCurrency/wiki/Money-Value-Arguments)

This limit is applied after all other price calculations are done, and defines the minimum price to teleport to any waystone.

#### maxWarpCost
Type: [Money Value](https://github.com/Lightman314/LightmansCurrency/wiki/Money-Value-Arguments)

This limit is applied after all other price calculations are done, and defines the maximum price to teleport to any destination via waystone, warp plate, etc.

If not defined (left at `"null;empty"`) this limit will not be applied
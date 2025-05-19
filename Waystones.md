**IMPORTANT NOTES**
This is the guide for the 1.21 waystones compatbility. If you are using Minecraft 1.20, please see the 1.20 guide [here](https://github.com/Lightman314/LightmansCompat/wiki/Waystones-1.20).

## Waystones Monetary Warp Cost
In 1.21+ the Waystones mod has a config file that allows you to customize your warp costs in excruciating detail, and they have a very cool API that I'm able to use to register new functions, etc. that can be processed and handled by this config option. Default details on how this config option works can be found on Waystones wiki [here](https://mods.twelveiterations.com/minecraft/waystones/guides/config#modifiers), my compat simply adds the following modifier options to their system:

#### lcompat:add_money_cost(money_value)
Similar to the built-in `add_xp_cost` modifier, it adds the specified money value to the warp cost.

Example: `"[is_interdimensional] lcompat:add_money_cost(coin;5-lightmanscurrency:coin_gold)"`

Note: If the current warp cost is a different/incompatible money type, the existing cost will be overwritten with this new value.

#### lcompat:scaled_add_money_cost(variable,valuePerPrice,money_value)
Similar to the built-in `scaled_add_xp_cost` modifier, it adds the specified money value at a scale based on the value of the defined variable.

Unlike it's built-in counterpart it also has a `valuePerPrice` field that is divided to the given scaled value, such that the scaled price is `price * (variable/valuePerPrice)`

Example: `"[is_not_interdimensional] lcompat:scaled_add_money_cost(distance,5,coin;1-lightmanscurrency:coin_iron)"`


Note: If the current warp cost is a different/incompatible money type, the existing cost will be overwritten with this new value.

#### lcompat:multiply_money_cost(multiplier)
Similar to the built-in `multiply_xp_cost` modifier, it multiplies the current warp cost by the given multiplier.

Example: `"[source_is_warp_plate] lcompat:multiply_money_cost(0)"`

#### lcompat:min_money_cost(money_value) & lcompat:max_money_cost(money_value)
Similar to the built-in `min_xp_cost` & `max_xp_cost` modifier, it applies a minimum/maximum warp cost to the current monetary cost.

Example `"lcompat:max_money_cost(coin;1-lightmanscurrency:coin_diamond)"`

Important Notes: Min/Max Money Costs are only applied if the current cost is empty or if it's the same type of money.

### Special Note:
All `money_value` arguments follow the standard [Money Value](https://github.com/Lightman314/LightmansCurrency/wiki/Money-Value-Arguments) formatting
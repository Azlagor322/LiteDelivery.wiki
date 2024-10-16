# About
Delivery station accepts and give deliveries. The station is bound to any existing Entity. To create an active station, go to any Entity and look at it, then enter the command `/ldelivery create <station_config_name> <station_custom_new_name>`
# Create config
Create a new file in `plugins\LiteDelivery\pack_configs`  
Let's call our file `test.json`  
Now we have a new file at `plugins\LiteDelivery\pack_configs\test.json`
```json
{
  "icon": {
    "amount": 1,
    "material": "OAK_LOG",
    "lore": [
      "§7A simple trade pack for test."
    ]
  },
  "display_name": "§aTest Pack",
  "level_required": 0,
  "attributes": {
    "pack_lifetime": 1800,
    "potionEffects": [
      {
        "type": "SLOW",
        "level": 2
      },
      {
        "type": "WEAKNESS",
        "level": 1
      }
    ],
    "blocked_commands": [
      "/spawn",
      "/home"
    ],
    "reload": [
      "default:3600",
      "permission.vip:1800",
      "permission.vip+:900"
    ],
    "additional_reward_per_block": 0.1
  },
  "costs": [
    {
      "amount": 64,
      "material": "OAK_LOG"
    },
    {
      "amount": 1,
      "material": "OAK_LOG",
      "display_name": "Magic oak"
    }
  ],
  "crafter_reward": {
    "message": "You have received your share of the reward for crafting the Test Pack.",
    "currency": 20,
    "exp": 50,
    "commands": []
  },
  "deliverer_reward": {
    "message": "You have successfully delivered the Test Pack!",
    "currency": 80,
    "exp": 200,
    "commands": []
  }
}
```
`"icon"` - Pack icon (LiteItem https://github.com/Azlagor322/LiteCore/wiki/Lite_items)
`"display_name"` - Display name of pack  
`"level_required"` - Required rank at which you can take delivery (See https://github.com/Azlagor322/LiteCore/wiki/Levels)
`"attributes"`:
1. `"pack_lifetime"` - Delivery time. After the time expires, delivery fails
2. `"potionEffects"` - Effects that will be permanently applied to the player during delivery
3. `"blocked_commands"` - List of commands that are prohibited to be used during delivery
4. `"reload"` - Pack reload time. If a player get a pack for delivery, he will be able to deliver it again after some time. Varies depending on privileges
5. `"additional_reward_per_block"` - Additional reward for distance  

`"crafter_reward"`/`"deliverer_reward"` - Reward for completing delivery
1. `"message"` - reward message
2. `"currency"` - reward currency
3. `"exp"` - reward exp
4. `"commands"` - reward commands (example: `/money give %player_name% 500`)


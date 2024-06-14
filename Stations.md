# About
Delivery station accepts and give deliveries. The station is bound to any existing Entity. To create an active station, go to any Entity and look at it, then enter the command `/ldelivery create <station_config_name> <station_custom_new_name>`  
Create 2 entities and set them as delivery stations. After this, you will be able to accept the order at 1 station and deliver the order to another.  
After creating an order, the plugin selects 1 random station from all that accept this pack
# Create config
Create a new file in `plugins\LiteDelivery\station_configs`  
Let's call our file `test.json`  
Now we have a new file at `plugins\LiteDelivery\station_configs\test.json`
```json
{
  "id": "test_station",
  "give_packs": [
    "newbie_pack",
    "test"
  ],
  "accept_packs": [
    "newbie_pack",
    "test"
  ],
  "active_time": [
    "10:00-22:00"
  ]
}
```
`"id"` - id station config  
`"give_packs"` - packs that the station can give  
`"accept_packs"` - packages that the station can accept  
`"active_time"` - time when the station is active (real time of the server machine). Format: hours:minutes:day_of_week.  
Examples `"active_time"`:  
1. `"10:00-22:00"` - The station is open all days from 10 to 22 hours
2. `"10:00:1-22:00:1"` - The station is open on Mondays from 10 to 22 hours
3. `"20:00:6-22:00:7"` - The station is open on Saturday and Sunday from 20 to 22 hours


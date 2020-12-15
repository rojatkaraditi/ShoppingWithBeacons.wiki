# `Discount App` 

This app has only one activity (view/screen). It shows items from three different aisles, namely "Produce", "Grocery"  and "LifeStyle".
The main aim of the app is to detect nearby Bluetooth beacons. For demonstration purposes, every beacon has a designated region (in our case aisles).
When any user comes near any beacon using Bluetooth ranging, the app will show the designated aisles items.

## `Main Screen`
<img src="https://github.com/rojatkaraditi/ShoppingWithBeacons/blob/master/Images/Screenshot_20201214_214802.png" width="200" height="395"><br>
For ranging beacons, we are using [Estimate SDK](https://developer.estimote.com/android/tutorial/part-3-ranging-beacons/).<br>
Beacons emit signals at certain intervals. Which then is received by App. App also gets signal strength value using which App can a rough idea where user can be.<br>
For the current scenario, we have 3 beacons and hence 3 regions.<br>
As the user comes near any of the beacon App will show designated region items.

## `Problem and Solution`
When a user is in the middle of two beacons App will detect either of the 2 beacons as the nearest beacon, which can be different for every iteration (ranging). In such a case, the App will refresh items frequently. Too frequent refresh can have a negative effect on user experience.<be>

For solution, App waits for 3 consecutive same beacons as the nearest beacon. 
- For this, App saves the last 3 results of ranging (only the last 3 nearest beacons).
- If the last 3 results are the same then App shows items of a region designated to the last nearest beacon.
- Else App will not change the current items.
- If the App does not detect any reasons for 45 seconds it will show every item.

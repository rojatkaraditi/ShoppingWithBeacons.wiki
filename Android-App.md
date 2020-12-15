# `Discount App` 

This app has only one activity (view/screen). It shows items from three different aisles, namely "Produce", "Grocery"  and "LifeStyle".
The main aim of the app is to detect nearby Bluetooth beacons. For demonstration purposes, every beacon has a designated region (in our case aisles).
When any user comes near any beacon using Bluetooth ranging, the app will show the designated aisles items.

## `Main Screen`
<img src="https://github.com/rojatkaraditi/ShoppingWithBeacons/blob/master/Images/Screenshot_20201214_214802.png" width="200" height="395"><be>

## `Beacons`
Bluetooth beacons are hardware transmitters - a class of Bluetooth low energy devices that broadcast their identifier to nearby portable electronic devices. For ranging beacons, we are using [Estimate SDK](https://developer.estimote.com/android/tutorial/part-3-ranging-beacons/).<br>
### `Beacons Ranging`
There are two types of scanning for the beacons. One is monitoring and the other one is ranging. In our app, we are using ranging. While monitoring creates a virtual fence to detect when you’re moving in and out, ranging actively scans for any nearby beacons and delivers results to you every second.

Let’s say we defined a “supermarket” region. With monitoring, our app will be notified whenever the user enters and exits the region. But if we start ranging for the exact same region, we’ll instead get a full list of matching beacons currently in range—complete with their UUID, major, and minor values.

Each beacon broadcasts its Bluetooth signal with a certain strength—a strength that diminishes as the signal travels through the air. This enables the app to make a rough estimation of how far the beacon is. This signal strength is RSSI. If the value is -60 to -80 then the user is near to the beacon. If the value is less -80 then the user is far away from the beacon. We are starting to range by setting only the UUID of the beacons. 

onBeaconsDiscovered is a function in setRangingListener where the app receives all the beacon details like its UUID, Major, Minor, RSSI value.

Beacons emit signals at certain intervals. Which then is received by App. App also gets signal strength value using which App can a rough idea where user can be.<be> 
For the current scenario, we have 3 beacons and hence 3 regions.<br>
As the user comes near any of the beacon App will show designated region items.

## `Problem and Solution`
When a user is in the middle of two beacons App will detect either of the 2 beacons as the nearest beacon, which can be different for every iteration (ranging). In such a case, the App will refresh items frequently. Too frequent refresh can have a negative effect on user experience.<be>

For solution, App waits for 4 consecutive same beacons as the nearest beacon in ranging result. 
- For this, App saves the last 4 results of ranging (only the last 4 nearest beacons).
- If the last 4 results are the same then App shows items of a region designated to the last nearest beacon.
- Else App will not change the current items.
- Also, as beacons are not detected as quick, App has a timer running for 4 seconds, if in 4 seconds there are no beacons found, the app assumes that the user is still near the last nearest beacon and add that beacons as the result of ranging (add a simulated ranging result).
- whenever any beacon is discovered currently running 4-seconds timer is stopped and new is set.
- At last, if the App does not detect any beacons for 45 seconds it will show every item.

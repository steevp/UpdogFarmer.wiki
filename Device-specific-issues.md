Many devices are preventing apps from running in the background by default. Here are some settings you can mess with to fix that:

## All devices  
* Disable **Battery Optimization**: This is the standard Android "doze mode." Usually it doesn't cause any problems, but on some devices it might. This setting should be located under **Settings > Battery > Battery Optimization**. Find Idle Daddy there and set it to **Don't optimize**.  
* Enable **Keep Device Awake**: This option forces Idle Daddy to use a partial WakeLock to prevent your CPU from sleeping. You can find it in the Idle Daddy settings.

## Huawei  
* **Protected apps**: Huawei phones don't let apps run while the screen is off unless you mark them as "protected." This setting should be located under **Settings > Battery Manager > Protected apps**. Find Idle Daddy there and hit the switch toggle to make it "protected."

## Oneplus  
* Oneplus phones like to kill background services that run for more than a few minutes. You must "lock down" Idle Daddy to prevent it from being killed by the system. Tap the "Recents" button to show the list of recent apps, then tap the lock icon next to Idle Daddy to lock it down.

## Xiaomi  
* **Manage apps battery usage**: This setting should be located under **Settings > Battery & Performance > Manage apps battery usage**. Find Idle Daddy there and exclude it to disable MIUI battery saver.
* **MIUI Optimization**: Should be located under **Settings > Additional Settings > Developer Options > MIUI Optimization**. Turn it off.
* **Memory Optimization**: Should be located under **Settings > Additional Settings > Developer Options > Memory Optimization**. Turn it off. 

## Other Devices
* If your device isn't listed or you're still having trouble, you might find some more useful hints by searching <YOU DEVICE> + "allow background apps"
* If your device supports it, you might also consider flashing it with a community ROM like LineageOS. These tend to be a little more friendly towards background apps in my experience.
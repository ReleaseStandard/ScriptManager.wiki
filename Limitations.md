# Limitations from plateform
## Application killing
There seem to be no way to keep scripts running when application is killed see. <br />
Under the hood it's [WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager) so the script will restart when application got killed (eg: swipe on current applications running).

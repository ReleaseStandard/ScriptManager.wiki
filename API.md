# API reference
To receive an event in your script, you have to implement corresponding callback.
## Callbacks that may be implemented
### Receive sms
```bash
function smsReceived() {
   from="$1";
   body="$2";
   echo "Message \"$body\" received from $from";
}
```
```
Message "hi" received from +33600000000
Message "another" received from +33600000000
```
## Functions that can be used in scripts
### Send sms
```bash
to="+33600000000";
body="hi there";
smsSend $to "$body";
```
```
```
### Activate wifi
```bash
state="true";
activateWifi $state;
```
```
```
### Activate bluetooth
```bash
state="true";
activateBluetooth $state;
```
```
```
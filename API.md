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

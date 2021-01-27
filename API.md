# API reference
## SMS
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
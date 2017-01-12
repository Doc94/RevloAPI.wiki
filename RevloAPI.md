RevloAPI is the main class. have all methods what you need to execute requests.

## RevloAPI Class

[RevloAPIClass](https://github.com/Doc94/RevloAPI/blob/master/src/main/java/net/mrdoc/revloapi/RevloAPI.java).

The methods in this class are:

### RevloAPI(String key)
```
Info: Generate a instance for RevloAPI
Return: RevloAPI Instance
```
**Parameters**
* ```key``` : String - Key for use the API

### .setDEBUGMODE(boolean debug)
```
Info: Set enabled or disabled the debugmode (Show more info in console)
```
**Parameters**
* ```debug``` : boolean - TRUE or FALSE for enabled or disabled the DEBUGMODE

### .getRewards()
```
Info: Get all rewards registered for the user.
Return: Set<Reward>
```

### .getRewards(int page)
```
Info: Get all rewards registered for the user.
Return: Set<Reward>
```
**Parameters**
* ```page``` : Integer - The page to get info

### .getRedemption(int id)
```
Info: Get a Redemption instance
Return: Redemption
```
**Parameters**
* ```id``` : Integer - The Redemption's id
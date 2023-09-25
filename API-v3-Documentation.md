*Please note:*
 - The v3 (BETA) API frontend will be located at `https://api.blockcoin.repl.co`.
- *All below instances must proceed the API frontend. If parameters are missing, responseCode of 404 is returned. If parameters are invalid or the server had an error, responseCode of 500 will be returned. Otherwise responseCode of 200 will be returned.*
- Example responses for every possible status code will be shown. If none is shown for a specific code, it will be the Replit default.
 - **These calls WILL NOT work. This is the documentation for the new future server revision.**
<br><br>

## Account and User-related endpoints
### `/user/createsession&usr={user}&pass={password}&agenttype={agent}` - Create a login session.

**Inputs:** 
- `user`: the username of the user to login.
- `password`: the password of the user.
- `agent`: a unique short indicator of the agent. This should be `4` for a website, `5` for an app, or `6` for other. **Do not submit this parameter as any number less than `4` or greater than `6`.**

**Result (200):**
```json
{
    "balance": float,
    "username": string
    }
```
- `balance`: the BlockCoin balance of the user.
- `username`: the username of the balance that was requested.

<br><br><br>

### `/getbalance&usr={user}` - Get the current BlockCoin balance of a user

**Inputs:** 
- `user`: the username of the user to get the balance of.

**Result (200):**
```json
{
    "balance": float,
    "username": string
    }
```
- `balance`: the BlockCoin balance of the user.
- `username`: the username of the balance that was requested.

<br><br><br>

## Server-related endpoints
### `/ping` - Ping the server to awaken it (you can do this when your app initializes, then wait for the response).

**Inputs:** 
none

**Result:**
```json
{
    "message": str
    }
```
- `message`: "Server awakened" if the startup was successful. If not, nothing will be returned.

<br><br><br>


### `/transaction/{password}/{from}/{to}/{amount}` - Perform a BlockCoin transaction [LEGACY]
NOTE: This still works, though it is not the preferred way to perform a transaction.

**Inputs:** 
- `password`: The BlockCoin password of the user  `from`.
- `from`: The username of the user from whom the transaction is occurring.
- `to`: The user to whom the BlockCoins are being given.
- `amount`: The amount of BlockCoins to give user `to`.

**Result:**
```json
{
    "amount": float,
    "fromUser": string,
    "success": bool,
    "toUser": string
    }
```
- `amount`: The amount of BlockCoins given to user `toUser` and deducted from `fromUser`
- `fromUser`: The username of the user that performed the transaction.
- `success`: `true` If the transaction completed, `false` otherwise. If `success` is `false`, - an additional parameter `reason` will contain a string of the error message.
- `toUser`: The user that received `amount` of BlockCoins.

<br><br><br>

### `/codetransaction/{password}/{from}/{to}/{amount}` - Create a BlockCoin transaction
NOTE: For security, this is an indirect transaction. When the api is called, the **only** thing that occurs is a random code with information is generated. The info is stored in the server, and when one uses the `retrieve` call, with a code, only then does the transaction occur. This way you can create a QR code for the `transaction_code` and have a program scan it to run the transaction.

**Inputs:** 
- `password`: The BlockCoin password of the user  `from`.
- `from`: The username of the user from whom the transaction is occurring.
- `to`: The user to whom the BlockCoins are being given.
- `amount`: The amount of BlockCoins to give user `to`.

**Result:**
```json
{
    "amount": float,
    "fromUser": string,
    "success": bool,
    "toUser": string,
    "transaction_code": int
    }
```
- `amount`: The amount of BlockCoins given to user `toUser` and deducted from `fromUser`
- `fromUser`: The username of the user that performed the transaction.
- `success`: `true` If the transaction completed, `false` otherwise. If `success` is `false`, - an additional parameter `reason` will contain a string of the error message.
- `toUser`: The user that received `amount` of BlockCoins.
- `transaction_code`: The identification of the transaction.

<br><br><br>

### `/retrieve/{password}/{user}/{code}` - Perform a BlockCoin transaction from a code

**Inputs:** 
- `password`: The BlockCoin password of the user `user`.
- `user`: The username of the user who is receiving the BlockCoin.
- `code`: The transaction code.

**Successful Result:**
```json
{
    "amount": float,
    "fromUser": string,
    "success": bool,
    "toUser": string
    }
```
- `amount`: The amount of BlockCoins given to user `toUser` and deducted from `fromUser`
- `fromUser`: The username of the user that performed the transaction.
- `success`: `true` if the transaction completed, `false` otherwise. If `false`, see the error response for info.
- `toUser`: The user that received `amount` of BlockCoins.

**Invalid Result:**
```json
{
    "success": bool,
    "reason": string
    }
```
- `success`: `true` if the transaction completed, `false` otherwise. If `true`, see the successful response for info.
- `reason`: The reason for the failed transaction.

<br><br><br>

### `/login/{password}/{user}` - Verify the correct password/username combination.
NOTE: This is generally used if you wish to create a third-party BlockCoin app or resource.

**Inputs:** 
- `password`: The password of the `user`.
- `user`: The user attempting to login.

**Result:**
```json
{
    "success": bool,
    "message": string,
    "code": int,
    "user": string
    }
```
- `success`: `true` if the password/combination is correct or `false` otherwise.
- `message`: A brief message stating the reason for the `code`.
- `success`: The success code: `0` for correct password/username combination; `1` if the user's password is null; `2` User has not set up a password; or `3` if the password is incorrect.
- `user`: The username of the user that attempted login.
<br><br><br>

### `/profile/{user}` - Return the profile details for the user
NOTE: This is in BETA, as some parameters are never updated.

**Inputs:** 
- `user`: The BlockCoin user to return profile details for.

**Result:**
```json
{
    "aboutme": string,
    "badges": array,
    "balance": float,
    "bannerColor": string,
    "exists": bool,
    "followers": array,
    "joinedOn": string,
    "pfp": string,
    "username": string
    }
```
- `aboutme`: The text field for the user.
- `badges`: A list of strings, each string will be an ID of the badge.
- `balance`: The amount of BlockCoins the user has.
- `bannerColor`: A string ("blue", "red", "orange", etc.) of the banner color that the user chose.
- `exists`: `true` if this user is a registered account, `false` otherwise.
- `followers`: A list of strings where each string is a username of the user's friends.
- `joinedOn`: A human-readable date of the account creation.
- `pfp`: The *full* URL of the profile pic.
- `username`: The username of the user.

<br><br><br>

### `/update-profile/{user}/{password}/{aboutme}/{bannerColor}/{pfpimg}` - Change the profile info of the user (BETA)
NOTE: This call has replaced the `update-aboutme` call.<br>
**IMPORTANT:** The `pfpimg` must be a URL *excluding* the `http://` or `https://` preceding it (you may split text at "//"); AND you must replace all instances of "/" in the string with a hash (#). Example: from `https://myurl/image/1234` to `myurl#image#1234`. If this is not done, error 404 will be returned or you may mess up the user's account.

**Inputs:** 
- `user`: the username of the user.
- `password`: The BlockCoin password of the `user`.
- `aboutme`: The new aboutme for the user.
- `bannerColor`: The new banner color for the user. This can be text up to 8 characters.
- `pfpimg`: The new URL to the PFP image, formatted as mentioned above.

**Result:**
```json
{
    "success": bool,
    "reason": int
    }
```
- `success`: `true` if the update was successful, otherwise `false`.
- `reason`: The reason for `success`. `1` for user not found, `2` for incorrect password, `3` for aboutme containing profanity, `4` for aboutme length too long (max 250 characters, and be sure it contains no ":", "/", or "\".), `5` for banner color name too long, `6` for pfp image URL too long, and `0` for success.

<br><br>
****
**Contact:**<br> 
For help or third-party resource requests, DM busybird15 or S4IL on Discord.<br>
Official BlockCoin Discord server: https://discord.gg/xHFW9dejD5<br>
Official website: https://blockcoinweb.weebly.com
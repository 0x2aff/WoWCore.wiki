# Packets
## Login
### Commands

**Opcodes**

| Name                | Value |
|---------------------|-------|
| LOGON_CHALLENGE     | 0x00  |
| LOGON_PROOF         | 0x01  |
| RECONNECT_CHALLENGE | 0x02  |
| RECONNECT_PROOF     | 0x03  |
| REALM_LIST          | 0x04  |
| XFER_INITIATE       | 0x30  |
| XFER_DATA           | 0x31  |

**Authentication results**

| Name                     | Value | Info                                                             |
|--------------------------|-------|------------------------------------------------------------------|
| LOGIN_SUCCESS            | 0x00  | Successful.                                                      |
| LOGIN_FAILED0            | 0x01  | Unable to connect.                                               |
| LOGIN_FAILED1            | 0x02  | Unable to connect.                                               |
| LOGIN_BANNED             | 0x03  | This account has been closed and is no longer available for use. |
| LOGIN_UNKNOWN_ACCOUNT    | 0x04  | The information you have entered is not valid.                   |
| LOGIN_INCORRECT_PASSWORD | 0x05  | The information you have entered is not valid.                   |
| LOGIN_ALREADY_ONLINE     | 0x06  | This account is already logged in.                               |
| LOGIN_NO_TIME            | 0x07  | You have used up your prepaid time for this account.             |
| LOGIN_DATABASE_BUSY      | 0x08  | Could not log in.                                                |
| LOGIN_VERSION_INVALID    | 0x09  | Unable to validate game version.                                 |
| LOGIN_VERSION_UPDATE     | 0x0A  | Downloading.                                                     |
| LOGIN_INVALID_SERVER     | 0x0B  | Unable to connect.                                               |
| LOGIN_SUSPENDED          | 0x0C  | This account has been temporarily suspended.                     |
| LOGIN_NO_ACCESS          | 0x0D  | Unable to connect.                                               |
| LOGIN_SUCCESS_SURVEY     | 0x0E  | Connected.                                                       |
| LOGIN_PARENT_CONTROL     | 0x0F  | Access to this account has been blocked by parental controls.    |
| LOGIN_LOCKED_ENFORCED    | 0x10  | You have applied a lock to your account.                         |
| LOGIN_TRIAL_ENDED        | 0x11  | Your trial subscription has expired.                             |
| LOGIN_BATTLE_NET         | 0x12  | This account is now attached to a Battle.net account.            |
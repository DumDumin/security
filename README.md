# Security

Hardware security key are mostly used for 2fa and passkeys.  

## Passkeys vs. Passwords

Passkeys are resistant to phishing attacks, because it only works on the correct domain. Fake websites cannot be used to steal you login session.

!Important: Synced Passkeys (through password managers) might be vulnerable (DEF CON 33)  
1. Cross-site scripting (XSS)
2. malicious browser extensions

## Yubikey

Management of existing keys via the [Yubico Authenticator](https://www.yubico.com/products/yubico-authenticator).  

Usage is protected by a PIN, which can only be tried 8 times in a row before the Yubikey is blocked and need to be resetted.  
This will delete every secret on the key.

## Banking

- Configure an online banking limit
- If possible buy via invoice to avoid giving out your banking details and easier refund process
  - Services like Klarna, Amazon Pay or PayPal allow payment via invoice (30 days) and are widely accepted

## Smartphone

- [Flash official firmware](https://flash.android.com/welcome) after buying and before using for any relevant services 

## Services

### EU based banks

- 2fa must be done via a device with a screen (app or chipTAN)

> no synced or hardware keys allowed by law

### Amazon

- allows to delete your password and phone number in favor for passkeys
- allows payment via invoice

> passkey usage ask for user authentication (PIN/vault browser extension unlocked)

> to access account section a code via email is needed

### GitHub

- does not allow to delete your password

Add 2FA via authenticator app (NOT sms)
Check "Keep my email addresses private"

### Saturn / MediaMarkt

- does not allow passkeys or 2fa

> Do not enter any banking details here!

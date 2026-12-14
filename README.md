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

### Proton (mail, drive, pass, ..)

13.12.2026

- email/username + password
  - 2fa via authenticator
  - 2fa via hardware key
- account recovery
  - sms and email (only to recover account, not encrypted data)
  - recovery phrase

### EU based banks

13.12.2026

- 2fa must be done via a device with a screen (app or chipTAN)
  - Registration of push tan app via online banking login
    - 2fa via sms+e-identity
    - 2fa per letter (qr code)

> no synced or hardware keys allowed by law

### PayPal

- login via email+password
  - 2fa via authenticator

> passkey available
> Activate 2fa via authenticator to disable sms as 2fa !!!

### Constar (telecommuniation)

13.12.2026

- login via phone number + password
  - 2fa via sms
 
> Passkey available on first login per device?? (could not use other than google..)
> WTF is this shit?

### Amazon

- allows to delete your password and phone number in favor for passkeys
- allows payment via invoice

> passkey usage ask for user authentication (PIN/vault browser extension unlocked)

> to access account section a code via email is needed

### Steam

13.12.2026

- sign in via steam guard app (scan QR code with the steam app)
- sign in via username+password
  - 2fa via steam guard app
  - 2fa via steam guard code
  - 2fa via recovery code
  - no steam guard app -> email(/sms)
 
> You can remove your phone number!

### GitHub

- does not allow to delete your password

Add 2FA via authenticator app (NOT sms)
Check "Keep my email addresses private"

### Saturn / MediaMarkt

- does not allow passkeys or 2fa

> Do not enter any banking details here!

### Cambio

13.12.2026

- login via username+password
- 2fa via sms

### Barmer

13.12.2026

- With e-identity (Personalausweis)

### Kleinanzeigen

13.12.2026

- Login via email+password
  - 2fa via verified device (app)
  - 2fa via email
  - 2fa via sms
- Passkey registration only via web site??

> Do not add any banking information

### Spotify (family account user)

13.12.2026

- Login via email + code as email

### DB Navigator

- Login via email+password
  - 2fa is possible (sms, authenticator app)
  - passkey is possible
  - backup codes are available
 
> use 2fa if any payment information are set, because password cannot be deleted

### Booking

13.12.2026

- Login via email+password
  - 2fa via authenticator
  - passkey available
 
> phone can be used to recover account, which is public for your hosts!
> You can delete your phone number

## Backups

### Signal

- local backup with recovery code to decrypt the backup

> Can also be used to migrate from a phone without a working camera

[Exam Practice: Cloud and AI Security Engineer Associate (SC-500)](https://app.pluralsight.com/assessment-pe/cloud-and-ai-security-engineer-associate-sc-500/intro)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q23

A security engineer needs to configure passwordless authentication for a workforce 
that includes both office workers with modern smartphones and factory floor workers 
who share workstations and cannot carry personal devices. 

The solution must eliminate passwords for both groups while meeting each group's 
operational constraints. 

Which combination of authentication methods should the engineer deploy?

---

### OPTION 01
Certificate-based authentication for office workers and temporary access passes for factory floor workers

### OPTION 02
Microsoft Authenticator app for all workers with shared device mode enabled on factory floor workstations

### OPTION 03
Windows Hello for Business for office workers and SMS one-time passcodes for factory floor workers

### OPTION 04
Microsoft Authenticator app for office workers and FIDO2 security keys for factory floor workers

---

# ANSWER

**OPTION 04: Microsoft Authenticator app for office workers and FIDO2 security keys for factory floor workers**

## Why the selected answer is correct

- **Office workers:** Microsoft Authenticator passwordless phone sign-in lets a user authenticate to Microsoft Entra ID without entering a username or password. The credential is key-based and tied to the phone; the sign-in is approved in the app with number matching and a PIN or biometric. This is a suitable fit for office workers who have modern smartphones. [1]

- **Factory floor workers:** FIDO2 security keys are portable, device-bound passkeys that users can carry and present to a shared workstation. FIDO2 uses origin-bound public-key cryptography and requires local user interaction. With a PIN or biometric configured on the key, the key can provide strong authentication without a password, even when the worker does not carry a personal phone. [2][3]

- Microsoft Entra lists both Microsoft Authenticator passwordless sign-in and passkeys (FIDO2) as supported primary authentication methods. Therefore, this combination eliminates passwords while matching the operational constraints of each group: phone sign-in for the mobile office workforce and a portable key for the shared-workstation workforce. [4]

---

## Why each unselected answer is not correct

- **OPTION 01 — Certificate-based authentication for office workers and Temporary Access Passes for factory workers:** Microsoft Entra certificate-based authentication is a valid phishing-resistant passwordless primary authentication method. However, a Temporary Access Pass (TAP) is a time-limited passcode used to bootstrap or recover registration for another strong authentication method; it is not an ongoing shared-workstation credential. It would leave factory workers needing another method and would not provide the durable, portable credential required for the scenario. [5][6]

- **OPTION 02 — Microsoft Authenticator app for all workers with shared device mode:** Microsoft Authenticator passwordless sign-in is valid for the office workers, but it is tied to a personal device and cannot meet the factory constraint for workers who cannot carry personal phones. Shared device mode helps applications manage sign-in state on a shared mobile device, but it does not replace the missing personal phone or provide a portable credential that factory workers can use across shared workstations. [1][7]

- **OPTION 03 — Windows Hello for Business for office workers and SMS one-time passcodes for factory workers:** Windows Hello for Business is a valid passwordless method, but SMS one-time passcodes do not satisfy the factory-floor constraint. The workers cannot carry personal phones, and Microsoft does not recommend SMS because it is susceptible to attack; it also explicitly advises passkeys (FIDO2), Windows Hello for Business, or certificate-based authentication for move-away guidance. Microsoft also scheduled retirement of Microsoft-provided SMS and voice authentication for February 1, 2027. [8][9]

The first part of Option 03 is not the problem; the factory-floor SMS credential is.

## References

1. [Passwordless sign-in with Microsoft Authenticator](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-passwordless-phone) - explains that Authenticator provides key-based passwordless sign-in tied to a registered device and unlocked with a PIN or biometric.
2. [Passkeys (FIDO2) authentication method](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-passkeys-fido2) - explains FIDO2 security keys, origin-bound public-key cryptography, local user interaction, and device-bound credentials.
3. [How to enable passkeys (FIDO2) in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-passkeys-fido2) - documents enabling FIDO2/passkey authentication and its sign-in behavior.
4. [Microsoft Entra authentication overview](https://learn.microsoft.com/en-us/entra/identity/authentication/overview-authentication) - lists Microsoft Authenticator passwordless and passkeys (FIDO2) as primary authentication methods.
5. [Microsoft Entra certificate-based authentication overview](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-certificate-based-authentication) - describes certificate-based authentication as a phishing-resistant passwordless primary authentication method.
6. [Configure a Temporary Access Pass](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-temporary-access-pass) - states that TAP is time-limited and used to onboard or recover another authentication method.
7. [Shared device mode for iOS devices](https://learn.microsoft.com/en-us/entra/msal/objc/shared-devices-ios) - describes shared-device application behavior for iOS, not a replacement for a worker's missing personal phone or a factory workstation credential.
8. [Windows Hello for Business overview](https://learn.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/) - documents a passwordless, device-bound Windows sign-in method.
9. [Microsoft Entra SMS authentication](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-sms-signin) - explains SMS first-factor sign-in, warns that SMS is not a recommended method, and recommends passkeys or other modern methods.

---

# Shared Device Mode (SDM)

[Shared device mode for iOS and Android](https://learn.microsoft.com/en-us/entra/msal/objc/shared-devices-ios)  

[How to Configure a Shared PC (Shared Device) Using Microsoft Intune Pepuri (English)](https://www.youtube.com/watch?v=GNIXtqwN6Ck)  

[How to Configure a Shared PC (Shared Device) Using Microsoft Intune Pepuri Ver.Eng 2026. 2. 16. 16:06 2026. 2. 16. 16:06](https://pepuri.limcm.kr/41)  

[How to Configure a Shared PC (Shared Device) Using Microsoft Intune Pepuri Ver.Eng 2026. 2. 16. 16:06](https://pepuri.tistory.com/41)  

[Control access, accounts, and power features on shared PC or multi-user Windows devices using Intune](https://learn.microsoft.com/en-us/intune/device-configuration/templates/configure-shared-device)  

## Example Scenarios

Differnt use access the same device throughout the day.

- meeting rooms
- traning centers
- factory floors
- kiosks

---
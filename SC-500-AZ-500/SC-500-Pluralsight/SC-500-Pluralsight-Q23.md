[Exam Practice: Cloud and AI Security Engineer Associate (SC-500)](https://app.pluralsight.com/assessment-pe/cloud-and-ai-security-engineer-associate-sc-500/intro)  

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q23

A security engineer needs to configure passwordless authentication for a workforce that includes both office workers with modern smartphones and factory floor workers who share workstations and cannot carry personal devices. The solution must eliminate passwords for both groups while meeting each group's operational constraints. Which combination of authentication methods should the engineer deploy?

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

- **Office workers:** Microsoft Authenticator passwordless phone sign-in eliminates the username-and-password entry. The credential is tied to the user's device and the sign-in is approved with the phone's number matching and a PIN or biometric. This is appropriate for office workers who have modern smartphones. [Microsoft Entra passwordless sign-in with Authenticator](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-passwordless-phone)

- **Factory floor workers:** FIDO2 security keys are portable, device-bound credentials that users carry and use with the shared workstations. A passkey (FIDO2) uses public-key cryptography and local user presence, so a worker can authenticate without entering a password even though the workstation is shared and the worker does not carry a personal phone. [Passkeys (FIDO2) authentication method](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-passkeys-fido2) and [Enable passkeys (FIDO2) in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-passkeys-fido2)

- Microsoft identifies Microsoft Authenticator passwordless sign-in and FIDO2 security keys as primary, passwordless authentication methods. Together, they fit the two distinct workforce scenarios while avoiding passwords for both groups. [Microsoft Entra authentication overview](https://learn.microsoft.com/en-us/entra/identity/authentication/overview-authentication)

## Why each unselected answer is not correct

- **OPTION 01 — Certificate-based authentication for office workers and Temporary Access Passes for factory workers:** Certificate-based authentication is a valid passwordless method, but a Temporary Access Pass (TAP) is a time-limited passcode intended to bootstrap or recover registration for another passwordless method. It is not a suitable permanent shared-workstation authentication credential for the factory workforce. Factory workers need a repeatable, portable credential such as a FIDO2 key. [Temporary Access Pass](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-temporary-access-pass)

- **OPTION 02 — Microsoft Authenticator app for all workers with shared device mode:** Microsoft Authenticator passwordless sign-in is suitable for office workers with smartphones, but it does not meet the factory constraint of workers who share workstations and cannot carry personal devices. Shared device mode addresses applications and shared devices for frontline scenarios; it does not turn a personal Authenticator credential into a suitable credential for users who have no personal phone. [Shared device mode for iOS and Android](https://learn.microsoft.com/en-us/entra/msal/objc/shared-devices-ios) and [Microsoft Authenticator passwordless sign-in](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-passwordless-phone)

- **OPTION 03 — Windows Hello for Business for office workers and SMS one-time passcodes for factory workers:** Windows Hello for Business is a valid passwordless option for office workers. However, SMS one-time passcodes are not the appropriate factory-floor solution: Microsoft recommends phishing-resistant methods such as FIDO2 for passwordless authentication and specifically warns that SMS is susceptible to attacks. Also, using personal-phone SMS is incompatible with the stated factory constraint. [Windows Hello for Business](https://learn.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/) and [SMS authentication and migration guidance](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-sms-signin)

## References

- [Microsoft Entra authentication overview](https://learn.microsoft.com/en-us/entra/identity/authentication/overview-authentication)
- [Passwordless sign-in with Microsoft Authenticator](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-passwordless-phone)
- [Passkeys (FIDO2) authentication method](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-passkeys-fido2)
- [How to enable passkeys (FIDO2) in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-authentication-passkeys-fido2)
- [Configure a Temporary Access Pass](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-temporary-access-pass)
- [Shared device mode for iOS devices](https://learn.microsoft.com/en-us/entra/msal/objc/shared-devices-ios)
- [Windows Hello for Business overview](https://learn.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/)
- [Microsoft Entra SMS authentication](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-authentication-sms-signin)

---

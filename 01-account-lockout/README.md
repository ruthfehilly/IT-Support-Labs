# 01. Account Lockout Investigation

## Scenario

This is a simulated service desk incident using fictional user details in a training environment. The ServiceNow ticket was recreated to document the exercise.

Jane Smith calls the service desk because she cannot sign in to her Windows PC after several unsuccessful attempts.

## Objective

Investigate the account in Active Directory, restore access as appropriate and verify successful sign-in. The accompanying call script demonstrates how identity verification would fit into the support process.

## Result

Unlocked Jane’s domain account without resetting her password. Confirmed successful Windows sign-in using her existing password.

## Tools

- Active Directory Users and Computers
- Windows Server domain controller ACIDC01
- Domain-joined Windows client
- ServiceNow practice environment

## Example Ticket

<img width="1247" height="604" alt="ServiceNow Ticket" src="https://github.com/user-attachments/assets/f6bc1ffc-f66b-4a56-9d86-ce7ed285309a" />

## Investigation and Fix

### 1. Gather information and establish identity

In the simulated call, I asked about the user’s location, affected device, exact error message, previous successful sign-in and recent password changes.

In a workplace, I would complete the organisation’s approved identity verification process before making account changes. Identity verification was simulated for this exercise.

### 2. Choose the appropriate action

Jane reported that Caps Lock had been enabled during her unsuccessful attempts and that she knew her existing password.

I therefore investigated whether unlocking the account would restore access before considering a password reset.

### 3. Locate the account

For this lab, I opened Server Manager on ACIDC01 and selected:

Tools → Active Directory Users and Computers

I used Find to locate Jane’s account, entered her name and selected Find Now.

In a workplace, I would use an authorised administration workstation and an account with the appropriate delegated permissions.

### 4. Check the account and unlock it

I opened Jane’s Properties and selected the Account tab.

I checked the user details to ensure I had selected the correct account, then selected Unlock account and applied the change.

No password reset was performed.

<img width="989" height="401" alt="Check Unlock Account" src="https://github.com/user-attachments/assets/9b8afdf1-2812-472b-b3a3-81b7f33328b3" />

### 5. Verify that access was restored

I returned to the client PC and successfully signed in as Jane using her existing password.

I also ran the following command:

    whoami

This confirmed which account was signed in. It does not establish who owns the computer.

<img width="1566" height="594" alt="Whoami" src="https://github.com/user-attachments/assets/afc75156-6c17-43ea-9729-22c18aa0d11d" />

### 6. Document the resolution

I recorded the action taken and successful sign-in in the recreated ServiceNow incident.

## Resolution Notes

Located Jane Smith’s domain account in Active Directory Users and Computers on ACIDC01.

Jane reported that Caps Lock had been enabled during her unsuccessful sign-in attempts and that she knew her existing password.

Selected Unlock account and applied the change. No password reset was required. Successful Windows sign-in was confirmed using the existing password.

Identity verification was simulated as part of the accompanying call scenario.

## What I Learned

1. Asking questions before making changes helps identify the appropriate action. An account lockout does not automatically require a password reset.

2. The account properties window initially closed unexpectedly during the unlock process. I reopened it and repeated the action because I was unsure whether the change had been applied. Successful sign-in provided stronger confirmation than relying on the checkbox alone.

3. A user’s explanation should be recorded as reported information. Caps Lock was a plausible explanation for the failed attempts, but I did not independently establish it as the cause.

4. Identity verification must follow the organisation’s approved procedure before an account is unlocked or its password reset.

## If the Issue Happened Again

I would investigate repeated failed authentication attempts, including possible saved credentials, and escalate according to the service desk’s procedures rather than repeatedly unlocking the account.

## Video Walkthrough

ruthfehilly.com

## Supporting Material

ruthfehilly.com

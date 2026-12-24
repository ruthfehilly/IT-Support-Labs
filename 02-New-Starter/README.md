# 02. New Starter - Account Setup and Permissions

## Scenario

This exercise simulated a service desk request using fictional user details in a training environment.

The Finance Manager requested an account for Jane Smith, who was due to join the department on Monday. Jane needed to sign in to a company Windows PC and access the Finance shared folder.

The request specified standard user access without administrator privileges. Manager approval was included in the fictional scenario.

## Objective 

The objective was to create Jane Smith’s Active Directory account following an approved new starter request, assign the appropriate group membership and verify sign-in and Finance shared folder access without granting administrator privileges.

## Result 

I created Jane Smith’s standard Active Directory account in the Finance OU and added her to GG_Finance without granting administrator privileges.

I verified successful Windows sign-in and the required password change at first logon. I confirmed that Jane could access the Finance shared folder and create, save, reopen and edit a test file.

I documented the actions and test results in a ServiceNow-style ticket mock-up, showing the simulated request as Closed Complete.

## Tools 

- Active Directory Users and Computers on ACIDC01
- Domain-joined Windows client PC
- File Explorer and the Finance network share
- ServiceNow-style ticket mock-up for documenting the simulated request

## Example Ticket 

<img width="1536" height="1024" alt="ServiceNow ticket " src="https://github.com/user-attachments/assets/32c44eac-d310-47ef-a10c-9c5d9135fc68" />

## Setup and Verification 

### 1. Reviewed the request and approval

I reviewed the simulated new starter request for Jane Smith, who was due to join Finance on Monday.

The request specified a standard domain account and permission to read, create and edit files in the Finance shared folder. Administrator privileges were not required.

Manager approval was supplied as part of the fictional scenario. In a workplace, I would confirm the requester’s authority and obtain any missing details or approvals before granting access.

### 2. Checked the existing environment

The Finance OU (Organisational Unit), GG_Finance security group and Finance shared folder had been prepared before this exercise.

The client PC was already joined to the domain, so no domain join was required. Jane did not have an existing Active Directory account.

### 3. Created Jane’s account

I opened Server Manager on ACIDC01 and selected:

Tools → Active Directory Users and Computers

I opened the Finance OU, selected New → User and entered Jane Smith’s details with the logon name jane.smith.

I set a temporary password and selected User must change password at next logon before completing account creation.

I excluded the temporary password from screenshots and recordings.

In a workplace, I would use an authorised administration workstation and an account with the appropriate delegated permissions.

### 4. Assigned Finance group membership

I opened Jane’s Properties, selected Member Of and added GG_Finance.

I retained her default Domain Users membership and saved the change. I did not add her to any administrator groups.

I assigned access through the existing Finance security group rather than adding Jane individually to the folder permissions.

<img width="1545" height="579" alt="Jane Group Membership " src="https://github.com/user-attachments/assets/3f4e271d-47cd-4354-b983-771a26a61c7c" />

### 5. Verify sign-in and password change

On the domain-joined client PC, I signed in using Jane’s temporary credentials and completed the required password change.

I confirmed that the Windows desktop loaded successfully.

### 6. Verify Finance folder access

While signed in as Jane, I opened File Explorer and entered the following path in the address bar:

    \\ACIDC01\Finance

I confirmed that Jane could open the folder, create a text file, save its contents, reopen it and make a further edit.

<img width="1547" height="575" alt="Jane Sign in and Permissions " src="https://github.com/user-attachments/assets/f1406498-6174-4124-8f5a-0684dde757e3" />

### 7. Update the service request

I recorded the account creation, group membership and successful test results in the ServiceNow-style ticket mock-up.

The mock-up illustrated progress updates, a completion message to the requester and closure as Closed Complete.

Credential handover was simulated. In a workplace, I would use the organisation’s approved secure handover process. I did not include passwords in the ticket.

## Resolution Notes 

Created Jane Smith’s Active Directory account (jane.smith) in the Finance OU. Set a temporary password with a mandatory change at first sign-in.

Added Jane to GG_Finance and retained Domain Users membership. No administrator privileges were granted. Finance folder access was provided through existing group permissions.

Verified successful Windows sign-in and password change on the domain-joined client PC. Confirmed access to \\ACIDC01\Finance by creating, saving, reopening and editing a test file.

All requested technical tasks were completed successfully. Secure credential handover was simulated for this lab. No passwords were recorded in the ticket.

## What I Learned 

1. **Grant only the access required.** I checked Jane’s group membership to ensure she received Finance folder access without administrator privileges or unnecessary permissions.

2. **Verify changes when the interface is unclear.** A display issue in the sandbox prevented me from reaching the Apply button. I used Enter to confirm the dialog, then reopened Jane’s Member Of
tab to verify that GG_Finance membership had been saved.

3. **Confirm the request before provisioning access.** Complete new starter details and the required managerial approval should be in place before creating an account or granting access.

## Video Walkthrough 

ruthfehilly.com 

## Supporting Material

ruthfehilly.com 

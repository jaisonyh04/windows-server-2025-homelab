### Scenario
Create a new Active Directory user account for a new hire in the HR department.

---
## 1. User Information

- First name: `Ana`
- Last name: `Naranjo`
- Username: `anaranjo`.
- Job title: `HR Assistant`.
- Department: `Human Resources (HR)`.

---
## 2. Create the user account

1. Open *Server Manager* → *Tools* → *Active Directory Users and Computers*.
2. Navigate to `corp.test` → `Corp` → `Users` → HR.
3. Right-click **HR** → **New** → **User**.
4. Enter the user's information.
5. Set a temporary password.
6. Select User must change password at next logon.
7. Click **Next** → **Finish**.

## 3. Configure user properties

1. Right-click **Ana Naranjo** → **Properties**.
2. Select the **Organization** tab.
3. Configure the following attributes:
   - Job title: `HR Assistant`
   - Department: `Human Resources`
4. Select the **General** tab.
5. In the **E-mail** field, enter `anaranjo@corp.test`.
6. Select the **Member Of** tab.
7. Click **Add** and enter `GG_HR`.
8. Click **Check Names** → **OK**.
9. Click **Apply** → **OK**.

## 4. Verification

1. Verify that the user account appears in the HR OU.
2. Verify that the user is a member of `GG_HR`.
3. Sign in to a domain-joined workstation using the new account.
4. Verify that Windows prompts the user to change the temporary password.

---
## 5. Ticket Documentation

```
# Ticket 007 - New Hire Account Provisioning

## Summary

Create a new Active Directory user account for a new
hire in the HR department.

## Actions Taken

1. Open **Active Directory Users and Computers**.
2. Navigate to the HR OU.
3. Create the new user account.
4. Configure the user properties.
5. Add the user to `GG_HR`.
6. Configure a temporary password.

## Verification

- Confirm that the account is located in the HR OU.
- Verify security group membership.
- Test domain authentication.

## Resolution

Successfully provisioned the new Active Directory user
account, assigned the required security group membership,
and verified domain authentication.
```


### Objective

Install the *Active Directory Domain Services (AD DS)* and *DNS Server* roles to prepare `DC01` for promotion to a Domain Controller.

---

1. Open *Server Manager* → *Manage* → Add Roles and Features.
2. Installation Type: *Role-based or feature-based installation* → **Next**.
3. Server Selection: `DC01` → **Next**.
4. Server Roles: Select *Active Directory Domain Services* → *Add Features* → *DNS Server* → *Add Features* → **Next**.
5. Features: Leave the default selections → **Next**.
6. Active Directory Domain Services: Read the information → **Next**.
7. DNS Server: Read the information → **Next**.
8. Confirmation: Enable *Restart the destination server automatically if required* → **Yes** → **Install**.
9. Wait for the installation to finish → **Close**.
## Scenario
A user report Low disk space on computer.
Applications freeze or close unexpectedly, preventing the user from completing their work.
The Help Desk technician marks the ticket **In Progress** and contacts the user.

---
## 1 - Verify the Issue

1. Confirm the affected computer’s name.
2. From an authorized Help Desk computer, connect to the affected workstation using the organization’s approved remote support tool. 
3. Explain what you’ll check and obtain the user’s consent for the session if required.
4. On the affected workstation, open _File Explorer_ → _This PC_ → right-click **Local Disk (C:)** → _Properties_. 
5. Record the total capacity and free space.
6. Open _Settings_ → _System_ → _Storage_ and check which categories are consuming the most space. 
7. Use that information to decide what to investigate first.

---
## 2 - Free Up Disk Space

1. Open *Settings* → *System* → *Storage* → *Cleanup recommendations*.
2. Review the suggested items and remove temporary files that are safe to delete.
3. Review **Downloads** and **Recycle Bin** contents with the user before removing anything they may need.
4. If it's a shared workstation with several local profiles saved, open *Settings* → *System* → *About* → *Advanced system settings* → User Profiles → *Settings...*.
5. Before removing a profile, confirm the profile is no longer needed on that computer, and any local files that must be retained have been backed up.
6. Treat the folder’s **Date modified** as a clue and confirm usage separately.
7. With authorized administrative access, select the approved profile and click **Delete**.
8. This removes its local files and settings from the workstation.

---
## 3 - Test the Resolution

1. Recheck the free space on `C:` and record the before-and-after values, what consumed the space, and what was removed or moved.
2. Ask the user to reopen the affected applications and repeat the task that was failing. 
3. Close the ticket once they confirm they can work normally.
4. If the applications still freeze or close, continue troubleshooting using the remaining symptoms.
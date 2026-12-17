## Purpose

Apply a default desktop wallpaper to domain users.

---
## 1 - Create a folder for the wallpaper

1. On `DC01`, create a folder:  `C:\Wallpapers`
2. Copy an image into it.
<img width="1275" height="763" alt="image" src="https://github.com/user-attachments/assets/08559f11-9987-482e-bd5a-5ef64381c2e9" />


> [!NOTE]
> Microsoft's Desktop Wallpaper policy specifies JPEG (.jpg) and bitmap (.bmp) image formats. PNG may work in practice, but it is not explicitly documented for this policy.

---
## 2 - Share the folder

1. Right-click the `Wallpapers` folder and select **Properties**.
2. Go to the Sharing tab and click the **Advanced Sharing...** button.
3. Check the **Share this folder** box.
4. Click the **Permissions** button.
5. Remove `Everyone` group. 
6. Add: `Authenticated Users`.
7. Set the Share Permissions to `Read`.
8. Navigate to the **Security** tab → **Edit...**.
9. Add `Authenticated Users`.
10. Grant `Read & Execute` permissions.

---
## 3 - Create the Desktop Wallpaper GPO

1. Open Server Manager → Tools → Group Policy Management.
2. Navigate to: `Forest: corp.test` → `Domains` → `corp.test` → `Corp`.
3. Right-click `Users` OU → **Create a GPO in this domain, and Link it here...**.
4. Type `Desktop Wallpaper` and click **OK**.
5. Right-click `Desktop Wallpaper` → **Edit**.
6. Navigate to: *User Configuration* → *Policies* → *Administrative Templates* → *Desktop* → *Desktop*.
7. Open *Desktop Wallpaper*.
8. Configure:

| Setting         | Value                             |
| --------------- | --------------------------------- |
| State           | `Enabled`                         |
| Wallpaper Name  | `\\DC01\Wallpapers\wallpaper.png` |
| Wallpaper Style | `Fill or Fit`                     |

9. Click **Apply** → **OK**.

---
## 4 - Prevent users from changing it

1. Navigate to *User Configuration* → *Policies* → *Administrative Templates* → *Control Panel* → *Personalization*.
2. Open `Prevent changing desktop background` and set it to `Enabled`.
3. Click **Apply** → **OK**.

---
## 5 - Verification

1. On `WIN11-01`, log in using a domain account.
2. Open PowerShell and run:

```
gpupdate /force
```

3. Verify:

```powershell
gpresult /scope user /r
```

Expected output:

```powershell
 Applied Group Policy Objects
    -----------------------------
        Desktop Wallpaper
```

4. Verify that the corporate desktop wallpaper is applied.
5. Verify that the **Background** settings are disabled (Settings → Personalization → Background).


<img width="1275" height="763" alt="image" src="https://github.com/user-attachments/assets/c45a3214-bed2-4ee1-9928-14c5a3fdbffd" />
<img width="1275" height="763" alt="image" src="https://github.com/user-attachments/assets/a55fa784-453c-41ee-af31-b4377f505887" />

---
### Why use a UNC (Universal Naming Convention) path?

A **UNC path** (Universal Naming Convention path) is a standardized format used in Microsoft Windows to locate and access files and shared resources (like printers or folders) on a local area network (LAN).

Unlike local file paths that rely on drive letters (e.g., `C:\Documents\file.txt`), a **UNC path** points directly to a network host and shared volume.

### Structure of a UNC Path

A UNC path always follows this syntax: `\\ServerName\ShareName\DirectoryPath\Filename.ext`

- **`\\ServerName`**: The computer, server, NAS device, or IP address hosting the resource (preceded by two backslashes).
- **`\ShareName`**: The name of the shared resource hosted on the specified network device. Access is controlled by the configured share and filesystem permissions.
- **`\DirectoryPath\Filename`**: The standard subfolder path and file name leading to the final target.

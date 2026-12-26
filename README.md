# Windows & Linux Bootable USB Checklist

A concise reference sheet for creating reliable bootable USB drives, multiboot toolkits, and custom Windows ISOs.

## 1. Choosing the Right USB Format
- **FAT32:** Best compatibility for UEFI systems (4 GB max single file size limit).
- **NTFS / exFAT:** Required for Windows ISOs with `install.wim` files larger than 4 GB.

## 2. Quick Tool Selection
- **Single OS Install:** Rufus / Universal USB Installer
- **Multiboot (Drag & Drop ISOs):** Ventoy
- **Multiboot (Categorized Menu):** YUMI / WinSetupFromUSB
- **Partition & Disk Repair:** GParted Live USB

## 3. Useful DISM Commands (Driver Injection)
Check available Windows editions inside `install.wim`:
```cmd
dism /Get-WimInfo /WimFile:"C:\WinWork\ISO\sources\install.wim"
```

Mount an image:
```cmd
dism /Mount-Image /ImageFile:"C:\WinWork\ISO\sources\install.wim" /Index:1 /MountDir:"C:\WinWork\Mount"
```
Inject all extracted `.inf` drivers recursively:
```cmd
dism /Image:"C:\WinWork\Mount" /Add-Driver /Driver:"C:\WinWork\Drivers" /Recurse
```
Save and unmount:
```cmd
dism /Unmount-Image /MountDir:"C:\WinWork\Mount" /Commit
```

## Full Guides & Documentation
- [Universal USB Tool Homepage](https://universalusbtool.com/)
- [Complete Guides & Troubleshooting Hub](https://universalusbtool.com/guides/)

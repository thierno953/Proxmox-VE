# Proxmox VE Validation

**Windows PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath "$env:USERPROFILE\p15-restore-test.txt"
```

**Linux**

```bash
sha256sum "$HOME/p15-restore-test.txt"
```

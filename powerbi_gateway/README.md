# Power BI On-Premises Data Gateway Troubleshooting

**Date:** **31/12/2026**  
**Issue:** `Ensure "PbiEgwService" is running in the Services control panel` / `Gateway service health check failed.`

---

## Resolution Steps

Open **Command Prompt as Administrator** and run the following commands in order.

### Step 1: Check if the Power BI Gateway service is installed
Verify whether the service exists on the machine and check its current status (`RUNNING` or `STOPPED`):

```cmd
sc query PBIEgwService
```

### Step 2: Start the gateway service
If the service state returns `STOPPED`, start it manually:

```cmd
net start PBIEgwService
```

### Step 3: Configure automatic startup (Optional)
Set the service to **Automatic (Delayed Start)** so it launches automatically after future system reboots:

```cmd
sc config PBIEgwService start= delayed-auto
```

### Step 4: Verify in the Gateway App
Return to the **On-premises data gateway** application window and click **Retry** to confirm the health check passes.

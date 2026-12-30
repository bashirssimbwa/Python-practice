**30/12/2026**
### Terraform Commands (Windows)

#### Installing Terraform

 Install Terraform using Windows Package Manager (`winget`)
  * Open **PowerShell** or **Command Prompt** and run:
  ```powershell
  winget install Hashicorp.Terraform
  ```
  * *What this does:* Uses Windows' built-in package manager (`winget`) to automatically locate, download, and install the official HashiCorp Terraform binary and add it to your system's `PATH`.



#### Verify the Version
Check that Terraform is installed and accessible:
```powershell
terraform -version
```
* *What this does:* Confirms Terraform is properly configured in your system `PATH` and prints the installed version number.

**30/12/2026**
### Terraform Commands (Linux)

#### Installing Terraform

* **Step 1:** Update the package list and install **wget** and **gpg** so the system can securely download and verify the **HashiCorp package**.
  ```bash
  sudo apt-get update && sudo apt-get install -y gnupg software-properties-common wget
  ```

* **Step 2:** Add HashiCorp GPG Key
  * Download and install HashiCorp's official security key:
  ```bash
  wget -O- https://hashicorp.com | \
  gpg --dearmor | \
  sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null
  ```

* **Step 3:** Add the Official HashiCorp Repository
  * Register the HashiCorp repository with the system's package sources:
  ```bash
  echo "deb [arch=\((dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://hashicorp.com \)(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
  ```

* **Step 4:** Update and Install Terraform
  ```bash
  sudo apt update && sudo apt-get install terraform
  ```

#### Verify the Version
Check the installed Terraform version:
```bash
terraform -version
```

**apt update:** refreshes the system's local catalog of available software packages. Checks  all configured online repositories (including the HashiCorp repository  added in Step 3) to see the latest software versions and dependencies available. It does not install or upgrade any software on its own, it simply updates the index so that subsequent **apt install** commands know where to find the newest versions.
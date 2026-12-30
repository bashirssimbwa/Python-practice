**30/12/2026**
### Google Cloud CLI (`gcloud`) Commands (Linux / WSL)

#### Installing Google Cloud CLI

* **Step 1:** Move to Your Native Linux Home Directory *(WSL Users Only)*
  ```bash
  cd ~
  ```
  * *What this does:* Switches you out of the slow Windows-mounted file system (`/mnt/c/...`) and into your native Linux home directory for faster performance.

* **Step 2:** Install Required Dependencies
  ```bash
  sudo apt-get update && sudo apt-get install -y apt-transport-https ca-certificates gnupg curl
  ```
  * *What this does:* Refreshes your package catalog and installs `curl` and `gnupg` so Ubuntu/WSL can securely fetch and verify packages over HTTPS.

* **Step 3:** Import the Google Cloud Public GPG Key
  ```bash
  curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor --yes -o /usr/share/keyrings/cloud.google.gpg
  ```
  * *What this does:* Downloads Google Cloud's official PGP signing key (``) and converts it into a binary keyring so `apt` trusts packages downloaded from Google.

* **Step 4:** Add the Google Cloud CLI Repository
  ```bash
  echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee /etc/apt/sources.list.d/google-cloud-sdk.list
  ```
  * *What this does:* Registers Google Cloud's official software repository in your system's package sources list and links it to the security key from Step 3.

* **Step 5:** Update and Install Google Cloud CLI
  ```bash
  sudo apt-get update && sudo apt-get install -y google-cloud-cli
  ```
  * *What this does:* Refreshes the package index to detect the newly added repository and installs the `gcloud` command-line tool.

#### Verify & Initialize
* **Check the installed version:**
  ```bash
  gcloud --version
  ```
  * *What this does:* Confirms `gcloud` is installed properly and displays the active SDK version.

* **Log in and set your default project *(WSL-friendly)*:**
  ```bash
  gcloud init --no-browser
  ```
  * *What this does:* Starts the authentication and project setup flow without relying on a Linux GUI browser—ideal for WSL terminals.

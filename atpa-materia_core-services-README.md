# Repository: atpa-materia_core-services

# Materia Backend

This repository hosts the backend services for Materia, designed to support high-performance, AI-powered functionalities for tax and accounting professionals.

---

## Local Setup

The backend consists of multiple (14 as of now) containers, that can be run locally using Rancher. 

### 1. Install Rancher Desktop
   We use this because Docker Desktop isn't friendly for enterprise licenses.

   > **IMPORTANT** 
   > Windows installation is slightly different. Rancher Desktop requires Windows Subsystem for Linux on Windows. This must be installed **prior** to running the Rancher Desktop installer.
   > Follow official installation guide from [Rancher Desktop website](https://docs.rancherdesktop.io/getting-started/installation#installing-rancher-desktop-on-windows)

   Download and install [Rancher Desktop](https://rancherdesktop.io/)

   > [!IMPORTANT]
   > Our current full backend requires 12 GB of RAM. 

   #### Windows
   1. Launch Rancher Desktop app.
   2. Go to "Preferences" -> "Container engine" -> "General" and select "dockerd" as your container engine.
   3. Update your Rancher RAM limit to 12 GB:
      - Close Rancher Desktop app
      - Shutdown WSL in powershell `wsl --shutdown`
      - Create or edit the file `.wslconfig` located at: `C:\Users\<YourUsername>\`
      ```
         [wsl2]
         memory=12GB    # Adjust up or down to what you need
         processors=2  # Optional: limit CPU cores       
      ```

   #### Mac
   1. Connect docker CLI to Rancher Desktop: `docker context use rancher-desktop`
   2. Verify by checking the "Client" tag from `docker info` command now says `rancher-desktop`
   3. Ensure Rancher app is running when you call `docker`
   4. Increase RAM limit to 12GB if possible. Go to "Rancher Desktop" -> "Settings" -> "Virtual Machine"


- **Authenticate Docker**:
   - Go to <https://tr1.jfrog.io/>
   - Authenticate using TR ESSO by clicking on the SAML SSO button 
   - Click in your profile in the top-right corner
   - Click on Set Me Up then in the Docker option
   - Click on **Generate Token**
   > **Important** At the time of this writing the default URL in the instructions doesn't work and you need to use `docker login tr1-docker.jfrog.io` 
   - Follow the instructions. Note that when you login, use your employee id, **not your email address**, password is the generated token.   


### 2. Complete Credentials/Secrets
   Because we can not commit secrets to Git, once you clone the repository, create a file called `src/.env.secrets` (this file is not tracked by git) and fill it as following:
   ```
   NEXTAUTH_SECRET=...
   SEC_API_KEY=...
   OPENAI_API_KEY=...
   COHERE_API_KEY=...
   MERGE_TEST_API_KEY=...
   MERGE_API_KEY=...
   CHECKPOINT_KEY=...
   CHECKPOINT_SECRET=...
   DATADOG_KEY=...
   SURALINK_TEST_ACCESS_TOKEN=...
   LOOPS_API_KEY=...
   METABASE_SECRET=...
   SPLIT_API_KEY=...
   REDUCTO_API_KEY=...
   CIAM_CIS_M2M_CLIENT_SECRET=...
   ```
   > [!TIP] 
   > Go to Engineering Onboarding Guide to copy secrets from attached Word doc or ask a team member on how to get those secrets

... (content continues)
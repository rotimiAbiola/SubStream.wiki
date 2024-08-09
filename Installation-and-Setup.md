## This section provides detailed instructions for setting up Substream on your server.

### Install Required Packages
Substream is intended to be simple to deploy, using only one script to configure your environment. This section will walk you through the stages that the script automates, so you can understand whatS happening under the hood. While you only need to run the script, this description will help you understand the setup process.

Run the Installation Script
To install and configure Substream, simply run the provided installation script. This script will automatically install all necessary software, create the required user, and configure your server to manage dynamic subdomains.
```
git clone https://github.com/rotimiAbiola/SubStream
cd SubStream
chmod + x setup.sh
sudo ./setup.sh
```
The script does the following:

* Installs Required Packages: Ensures that Python, Nginx, and OpenSSH Server are installed on your server.
* Creates the Host User: Sets up a special user called host with no password and no home directory, designed specifically to manage the subdomain configurations.
* Configures PAM and SSH: Modifies PAM (Pluggable Authentication Module) and SSH configurations to allow host to log in securely with an empty password and to automatically run the subdomain management script upon login.
* Sets Up Nginx: Configures Nginx to serve the subdomains created by Substream and ensures that Nginx starts on boot.
* Deploys the Python Script: Places a Python script on your server that handles the creation of subdomains and the cleanup process when the session ends.
* Configures Sudoers: Grants the host user permission to run necessary commands without requiring a password.
* Finalizes the Setup: Reloads the SSH service to apply the configuration changes and makes sure everything is working as expected.



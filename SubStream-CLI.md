# Introduction

The Substream CLI Tool is a command-line interface that streamlines the process of connecting local services to a remote Substream server. This tool automates port allocation, SSH configuration, and remote port forwarding, allowing users to expose their local services securely and effectively.

# How it works
1. Port Allocation


    The CLI tool communicates with a Flask backend service
* Automatic Port Management: Users do not need to manually configure or choose ports.
* Reduced Complexity: Simplifies the process of finding and using available ports.

2. SSH Command Execution


    The CLI tool constructs and executes an SSH command to set up remote port forwarding.
* Streamlined Setup: Automates the SSH configuration required to expose local services.
* Simplified Usage: Users only need to run a single command to configure port forwarding.

3. Error Handling


    The CLI tool includes error handling mechanisms to manage potential issues that may arise during port allocation or SSH configuration.
* Robustness: Ensures that the tool can handle various error scenarios gracefully.
* User Feedback: Helps users understand and resolve issues quickly.




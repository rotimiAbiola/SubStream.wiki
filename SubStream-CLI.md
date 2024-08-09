# Introduction

The Substream CLI Tool is intended to simplify and improve the experience of connecting local services to a distant Substream server. It automates common processes such as port allocation, SSH configuration, and remote port forwarding, allowing you to securely and efficiently expose your local services to the internet.

While it is feasible to host your Substream service without an agent, maintaining several clients can soon become inefficient. For example, you might need to manage many services, each with its own port, and doing so manually can be error-prone and time-consuming. Imagine needing to remember which ports are open or ensuring you're using the correct syntax for SSH commands—these chores can easily lead to errors or difficulties.

This is where the Substream CLI Tool really shines. It removes the difficulties of port management by automatically detecting which ports are available and ensuring that your SSH instructions are properly structured every time. This not only makes the process more intuitive, but also reduces the possibility of errors.

Whether you're managing a single service or coordinating several clients and services, the CLI tool offers a simple, user-friendly interface. It enables you to easily manage your connections, allowing you to focus on what is most important: delivering your services securely and effectively.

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


# Installation
The Substream CLI Tool is designed to be as straightforward as possible. To get started, simply execute the cli.sh file, and you’re all set! With just this one step, you can begin running commands like substream 3000—it’s that easy.



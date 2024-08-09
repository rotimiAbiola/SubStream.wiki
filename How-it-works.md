Substream is a self-hosted service that creates and manages temporary subdomains on a server when a user enters in using SSH. It's intended to provide similar functionality to services such as Serveo, but with the extra benefit of being completely managed by you, the host. Let's get into the technical intricacies of how Substream works, with a focus on reverse port forwarding and the mechanisms that enable it.

## Understanding Reverse Port Forwarding.
Substream leverages the power of SSH (Secure Shell) to perform reverse port forwarding. This technique allows you to make a service running on a local machine accessible via a public URL. When you log into Substream via SSH, a temporary subdomain is created and mapped to your local service. This subdomain is managed by a proxy and is automatically cleaned up when your session ends.

Step-by-Step Breakdown
1. User Login and Subdomain Creation
      When a user logs into the Substream server, a script is triggered. This script performs the following tasks:

      Subdomain Generation: A unique subdomain is generated using a combination of random characters and numbers. For example, abc123.rtmdemos.name.ng.
Nginx Configuration: The script generates a new Nginx configuration file that proxies requests from the generated subdomain to the user’s local service. This configuration is then activated by reloading Nginx.
2. Reverse Port Forwarding Mechanism
      Once logged in, Substream uses SSH’s reverse port forwarding feature to map a local service on the user's machine to the newly created subdomain.

      For example:

      Local Service: Imagine you have a web application running on localhost:8000 on your machine.
Reverse Port Forwarding: Substream creates a reverse port forwarding rule that maps traffic from the public subdomain (e.g., abc123.rtmdemos.name.ng) to localhost:8000.

The SSH command might look like this:
```
ssh -R 80:localhost:8000 host@substream-server
```

This command forwards traffic from port 80 of the Substream server (the public-facing port) to port 8000 on your local machine.

3. Public Access to Local Services
      Once the reverse port forwarding is set up, your local service becomes accessible through the temporary subdomain. Anyone who visits abc123.rtmdemos.name.ng will be routed to your local application, as though it were hosted directly on the internet.

4. Session Management and Cleanup
      Substream monitors the user session. As long as the session is active, the subdomain remains live. When the user logs out, the following actions occur automatically:

* Nginx Cleanup: The Nginx configuration for the subdomain is removed, and the server is reloaded to apply the changes.

* Session Termination: The reverse port forwarding is halted, ensuring no residual connections remain.
    This ensures that each session starts fresh, with no leftover configurations or potential security risks from previous sessions.

# Networking: Tailscale & Subnet Routing

The network is designed for secure, encrypted remote access using an "Identity-Aware" overlay network.

## 🌐 The Overlay Network
I utilize **Tailscale** to create a secure mesh network between my **Arch Linux T480 (th3c0mp1l3r)** and the P920 server nodes. 

## 🌉 Subnet Routing
To bridge the encrypted mesh network with local physical devices, a dedicated LXC container serves as a subnet router.

### Configuration Steps:
1.  **Enable IP Forwarding:**
    ```bash
    echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.conf
    sudo sysctl -p
    ```
2.  **Advertise Routes:**
    ```bash
    tailscale up --advertise-routes=[YOUR_SUBNET_RANGE]
    ```
3.  **Result:** Remote peers on the Tailscale tailnet can securely access local network resources without requiring public port forwarding.
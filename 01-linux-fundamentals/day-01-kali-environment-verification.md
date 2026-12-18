# Day 1: Kali Linux Environment Verification

## Objective

Verify the Kali Linux lab environment and understand basic system and network information.

## Lab Environment

- Operating System: Kali GNU/Linux Rolling
- Version: 2025.4
- Virtualization: VMware
- Shell: Zsh
- User account: Regular user account

## Commands Practised

| Command | Purpose |
|---|---|
| `cat /etc/os-release` | Displays operating system information |
| `whoami` | Displays the current username |
| `id` | Displays user ID, group ID, and group memberships |
| `ip addr` | Displays network interfaces and IP addresses |
| `ip route` | Displays the routing table |
| `ping -c 4 1.1.1.1` | Tests connectivity to an IP address |
| `ping -c 4 google.com` | Tests connectivity using a domain name |

## Practical Findings

1. Confirmed that the operating system is Kali GNU/Linux Rolling, version 2025.4.
2. Identified the current user account and examined its UID, GID, and group memberships.
3. Inspected network interfaces, including the loopback and Ethernet interfaces.
4. Examined the routing table and identified the default gateway.
5. Successfully received all four ping replies when testing connectivity to `1.1.1.1`.
6. Successfully resolved `google.com` to an IP address and received all four ping replies.

## Key Concepts Learned

- **UID:** User Identifier; a numerical value assigned to a user account.
- **GID:** Group Identifier; a numerical value identifying a group.
- **Loopback:** A network interface used by a system to communicate with itself.
- **IP Address:** A numerical address used to identify a device on a network.
- **CIDR:** A notation used to represent IP network prefixes, such as `/24`.
- **Default Gateway:** The device that forwards traffic from a local network to other networks.
- **DNS:** Domain Name System; translates domain names into IP addresses.
- **ICMP:** A network protocol used by tools such as `ping` to test reachability.

## Security Notes

- All practical activities were performed in my own Kali Linux lab environment.
- Network and system information should be reviewed and sanitized before public documentation.
- Credentials, private keys, access tokens, and other sensitive information must never be uploaded to GitHub.

## Conclusion

I successfully verified my Kali Linux environment and practised basic commands for identifying the operating system, user information, network interfaces, routing information, and network connectivity.

# EUI-64 MAC to IPv6 Converter

A lightweight, client-side utility for network engineers and system administrators. This tool instantly converts Layer 2 MAC addresses into Layer 3 IPv6 addresses using the EUI-64 interface identifier standard.

## 🛠 Usage

Go to [the Github Page](https://eli-kha.github.io/mac-to-ipv6/)

## 🧠 How it Works (The Algorithm)

The tool follows the standard IPv6 Modified EUI-64 generation process:

1. **Split**: The 48-bit MAC address (e.g., 00:0C:29:0C:47:D5) is split into two 24-bit halves (00:0C:29 and 0C:47:D5).
2. **Insert**: The 16-bit reserved value FFFE is inserted in the middle (00:0C:29:FF:FE:0C:47:D5).
3. **Flip**: The 7th bit of the first byte (the "Universal/Local" bit) is inverted.
4. **Example**: A MAC starting with 00 becomes 02.
5. **Form** Interface ID: This creates the Interface ID (e.g., 020C:29FF:FE0C:47D5).
6. **Combine**: The Interface ID is combined with the subnet prefix (e.g., 2001:db8::) to form the final address: 2001:db8::020c:29ff:fe0c:47d5.

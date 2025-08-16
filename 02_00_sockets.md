<!-- Press Ctrl+Shift+V for preview mode -->
# Beej's Guide to Sockets - Chapter 2: What is a Socket?

## Core Concept
A **socket** is a way for programs to communicate over a network using standard Unix file descriptors - essentially treating network connections like files.

### Key Foundation
- **Everything in Unix is a file**: Network connections, pipes, terminals, actual files - all accessed through file descriptors (integers representing open files)
- **Socket creation**: Call `socket()` system function → returns a socket descriptor → communicate using `send()`/`recv()` (or even `read()`/`write()`)
- **Socket domains**: Focus on **Internet Sockets** (AF_INET/AF_INET6) which use IP addresses, not Unix sockets (local file paths) or X.25 (obsolete)

## Two Main Internet Socket Types

### 1. Stream Sockets (SOCK_STREAM)
- **Reliable, ordered, two-way communication**
- Data arrives in exact order sent ("1, 2" → "1, 2")
- Error-free transmission guaranteed
- **Uses TCP** (Transmission Control Protocol)
- **Examples**: telnet, ssh, HTTP, web browsers
- **Perfect for**: Applications requiring data integrity
- **Why these need TCP**: 
  - Telnet/SSH: Character order matters ("ls -la" can't become "la -ls")
  - HTTP: Complete data delivery required, headers must precede body

### 2. Datagram Sockets (SOCK_DGRAM)
- **Connectionless, unreliable communication**
- **Three key characteristics**:
  1. **May not arrive**: Packets can be lost completely
  2. **May arrive out of order**: Different routing paths cause reordering
  3. **If arrives, data is error-free**: Checksums ensure data integrity
- **Uses UDP** (User Datagram Protocol)
- **Examples**: tftp, DHCP, multiplayer games, streaming audio/video
- **Perfect for**: Speed-critical applications where occasional data loss is acceptable

### Why Use Unreliable UDP?
- **Speed advantage**: "Fire-and-forget" vs. tracking delivery/order
- **Application-level reliability**: Programs like tftp implement their own systems:
  - **Sequence numbers**: Each packet gets unique ID (`Packet #47`)
  - **ACK system**: Receiver sends acknowledgment (`ACK #47`)
  - **Timeout/retransmit**: If no ACK in 5 seconds, resend same packet
  - **Out-of-order handling**: Sender tracks which packets are confirmed regardless of ACK arrival order
- **Use cases**: Real-time applications (games, streaming) where dropped packets don't matter much

## HTTP Demonstration
You can manually send HTTP requests using telnet:
```bash
telnet example.com 80
GET / HTTP/1.0
[press RETURN twice]
```
This works because HTTP runs over TCP (stream sockets) and is text-based.

## Network Theory Fundamentals

### Data Encapsulation Process
1. Application creates data
2. Each protocol layer adds its header
3. **Example**: TFTP header → UDP header → IP header → Ethernet header
4. Receiving end strips headers in reverse order

### OSI 7-Layer Model
1. **Physical**: Hardware, cables, electrical signals
2. **Data Link**: Ethernet, Wi-Fi, MAC addresses (same network segment)
3. **Network**: IP routing between different networks
4. **Transport**: TCP/UDP - reliable/fast delivery between processes
5. **Session**: Manages conversations between applications
6. **Presentation**: Encryption, compression, data formatting
7. **Application**: Your programs, HTTP, FTP, DNS

### Simplified Unix Network Model
- **Application Layer**: telnet, ftp, your socket programs
- **Host-to-Host Transport**: TCP, UDP ← **Sockets connect here**
- **Internet Layer**: IP and routing
- **Network Access**: Ethernet, Wi-Fi, hardware

## Where Sockets Fit in the Stack

**Sockets = Application Layer Interface to Transport Layer**

```
Application Layer    ← Your C program calls socket(), send(), recv()
     ↕ [SOCKET API]  ← Sockets provide this interface
Transport Layer      ← TCP/UDP implementation in kernel
Network Layer        ← IP routing in kernel  
Data Link Layer      ← Ethernet driver in kernel
Physical Layer       ← Network hardware
```

### Key Insights
- **Sockets are NOT a protocol** - they're an **API** that lets your application access transport services
- **You only handle Application Layer** - everything below is automatic
- **Socket domains specify addressing**:
  - `AF_INET`: IPv4 addresses (192.168.1.1)
  - `AF_INET6`: IPv6 addresses  
  - `AF_UNIX`: File system paths (local only)
- **Socket types specify transport**:
  - `SOCK_STREAM`: TCP (reliable)
  - `SOCK_DGRAM`: UDP (fast)

## Key Takeaway
You work at the **Application Layer** using sockets to access **Transport Layer** services. The kernel and hardware handle everything else automatically when you use `send()` or `sendto()`. This abstraction lets you focus on your application logic rather than network implementation details.
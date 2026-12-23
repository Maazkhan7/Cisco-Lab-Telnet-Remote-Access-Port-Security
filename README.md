# 🔐 Cisco Lab: Telnet Remote Access + Port Security — Project 115

> **Tools:** Cisco Packet Tracer · IOS 15.1 · Router-on-a-Stick · VLANs · DHCP · Telnet · Port Security (Sticky MAC)

---

## 📌 Project Overview

This lab demonstrates a complete enterprise-style Layer 2/3 network with two critical security and management features configured from scratch:

1. **Telnet Remote Access** — Secure username-based remote management of the ISP router over VTY lines
2. **Port Security (Sticky MAC)** — Per-port MAC address binding with automatic shutdown on violation

The topology includes a Router-on-a-Stick (ISP), a Layer 2 switch, two VLANs (IT & HR), a DHCP server, and four end-user PCs — all verified end-to-end with pings, Telnet sessions, and web browser access.

---

## 🗺️ Network Topology

![Network topology](screenshots/topology.png)

```
        [Server-PT / DHCP Server: 10.1.1.2]
                      |
                 [ISP Router]  ← ROUTER-ON-A-STICK
                (GigabitEthernet 0/1 → 0/0 with subinterfaces)
                      |
                 [Switch0 - 2950-24]
               /    |    |    \
           Fa0/1  Fa0/2  Fa0/3  Fa0/4
            |      |      |      |
          [PC0]  [PC1]  [PC2]  [PC3]

VLAN 10 (IT)  → PC0 (Fa0/1), PC1 (Fa0/2) → 192.168.1.0/24
VLAN 20 (HR)  → PC2 (Fa0/3), PC3 (Fa0/4) → 192.168.2.0/24
DHCP Pool     → 10.1.1.0/24  (served by Server-PT)
Trunk Port    → Switch Fa0/24 → ISP Router Gi0/0
```

---

## ⚙️ Full Configuration

### 🔷 ISP Router — Router-on-a-Stick

```cisco
Router(config)#hostname ISP

! Physical uplink to switch (trunk side)
ISP(config)#interface gigabitEthernet 0/0
ISP(config-if)#no ip address
ISP(config-if)#no shutdown

! Subinterface for VLAN 10 (IT Department)
ISP(config)#interface gigabitEthernet 0/0.10
ISP(config-subif)#encapsulation dot1Q 10
ISP(config-subif)#ip address 192.168.1.1 255.255.255.0
ISP(config-subif)#ip helper-address 10.1.1.2

! Subinterface for VLAN 20 (HR Department)
ISP(config)#interface gigabitEthernet 0/0.20
ISP(config-subif)#encapsulation dot1Q 20
ISP(config-subif)#ip address 192.168.2.1 255.255.255.0
ISP(config-subif)#ip helper-address 10.1.1.2

! Uplink toward DHCP Server
ISP(config)#interface gigabitEthernet 0/1
ISP(config-if)#ip address 10.1.1.1 255.255.255.0
ISP(config-if)#no shutdown
```

---

### 🔐 Telnet Remote Access Configuration

> **Objective:** Allow `user1` and `user2` to remotely manage the ISP router over Telnet from any VLAN.

```cisco
! Set enable password
ISP(config)#enable secret maaz

! Domain name (required for crypto key generation)
ISP(config)#ip domain-name khan.com

! Generate RSA key (enables SSH as a bonus)
ISP(config)#crypto key generate rsa
! Key size: 1024 bits recommended

! Create local user accounts with privilege 15
ISP(config)#username user1 privilege 15 secret user1
ISP(config)#username user2 privilege 15 secret user2

! Configure VTY lines for Telnet
ISP(config)#line vty 0 1
ISP(config-line)#login local
ISP(config-line)#transport input telnet
ISP(config-line)#exit
```

#### ✅ Telnet Verification

```
! From PC2 — Telnet into ISP router via VLAN 10 gateway
C:\>telnet 192.168.1.1

User Access Verification
Username: user1
Password:
ISP#show running-config
```

```
! From PC1 — Telnet into ISP router via VLAN 20 gateway
C:\>telnet 192.168.2.1

User Access Verification
Username: user2
Password:
ISP#show running-config
```

Both users successfully authenticated and reached `ISP#` prompt — confirming privilege 15 access with no enable password prompt needed.

---

### 🛡️ Switch VLAN & Port Configuration

```cisco
! Create VLANs
Switch(config)#vlan 10
Switch(config-vlan)#name IT
Switch(config)#vlan 20
Switch(config-vlan)#name HR

! Access ports — VLAN 10 (IT)
Switch(config)#interface range fastEthernet 0/1-2
Switch(config-if-range)#switchport mode access
Switch(config-if-range)#switchport access vlan 10

! Access ports — VLAN 20 (HR)
Switch(config)#interface range fastEthernet 0/3-4
Switch(config-if-range)#switchport mode access
Switch(config-if-range)#switchport access vlan 20

! Trunk port toward router
Switch(config)#interface fastEthernet 0/24
Switch(config-if)#switchport mode trunk
Switch(config-if)#switchport trunk allowed vlan 10,20
```

---

### 🔒 Port Security — Sticky MAC with Shutdown

> **Objective:** Lock each access port to exactly 1 MAC address. Auto-learn it (sticky), and shut the port down immediately if any unknown device connects.

```cisco
Switch(config)#interface range fastEthernet 0/1-4
Switch(config-if-range)#switchport port-security
Switch(config-if-range)#switchport port-security mac-address sticky
Switch(config-if-range)#switchport port-security maximum 1
Switch(config-if-range)#switchport port-security violation shutdown
```

#### 📊 Port Security — Before Traffic (No MACs learned yet)

```
Switch#show port-security
Secure Port  MaxSecureAddr  CurrentAddr  SecurityViolation  Security Action
                (Count)       (Count)         (Count)
--------------------------------------------------------------------
    Fa0/1          1             0               0            Shutdown
    Fa0/2          1             0               0            Shutdown
    Fa0/3          1             0               0            Shutdown
    Fa0/4          1             0               0            Shutdown
```

#### 📊 Port Security — After Traffic (Sticky MACs learned)

```
Switch#show port-security address
               Secure Mac Address Table
----------------------------------------------------------------------
Vlan    Mac Address        Type          Ports    Remaining Age (mins)
----    -----------        ----          -----    --------------------
  10    0030.F25D.B578    SecureSticky   Fa0/1         -
  10    0001.C767.432C    SecureSticky   Fa0/2         -
  20    0090.0C39.8083    SecureSticky   Fa0/3         -
  20    0030.A333.90CA    SecureSticky   Fa0/4         -
----------------------------------------------------------------------
```

#### ⚠️ Port Security Violation — Live Trigger

When an unauthorized MAC connected to Fa0/1, the switch immediately:

```
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to down
%PM-4-ERR_DISABLE: psecure-violation error detected on Fa0/1, putting Fa0/1 in err-disable state.
%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address 0030.A333.90CA on port FastEthernet0/1.
```

Port Fa0/1 entered **err-disabled** state — no traffic passes until manually re-enabled by the administrator.

#### 🔄 Recovery from err-disable

```cisco
Switch(config)#interface fastEthernet 0/1
Switch(config-if)#shutdown
Switch(config-if)#no shutdown
```

---

## ✅ End-to-End Verification

### Ping Tests (from PC2)

```
C:\>ping 192.168.1.2       ! Ping PC in VLAN 10
Reply from 192.168.1.2: bytes=32 time<1ms TTL=127 ✅

C:\>ping 10.1.1.2           ! Ping DHCP Server
Reply from 10.1.1.2: bytes=32 time<1ms TTL=127 ✅
```

### Web Browser Test (PC2 → DHCP Server)

```
URL: http://10.1.1.2
Result: "WELCOME TO PROJECT 115" — Cisco Packet Tracer web server page loaded successfully ✅
```

---

## 🧠 Key Concepts Demonstrated

| Feature | Detail |
|---|---|
| Router-on-a-Stick | Single physical link, dot1Q subinterfaces for inter-VLAN routing |
| DHCP Relay | `ip helper-address` forwards DHCP requests across VLANs to centralized server |
| Telnet VTY | `login local` with privilege 15 accounts — remote CLI access verified from two PCs |
| Sticky Port Security | MACs auto-learned and locked per port — `violation shutdown` enforced |
| err-disable | Unauthorized MAC immediately shuts down the port — manual recovery required |
| VLAN Segmentation | IT (VLAN 10) and HR (VLAN 20) logically separated at Layer 2 |

---

## 📁 Repository Structure

```
📦 Project-115-Telnet-PortSecurity/
├── 📄 README.md
├── 📁 screenshots/
│   ├── topology.png
│   ├── ping-verification.png
│   ├── port-security-after.png
│   ├── port-security-before.png
│   ├── telnet-pc1-login.png
│   ├── telnet-pc2-login.png
│   └── web-browser-test.png
└── 📄 Project115.pkt       ← Packet Tracer file
```

---

## 📸 Screenshots

**Ping verification**

![Ping verification](screenshots/ping-verification.png)

**Port security after**

![Port security after](screenshots/port-security-after.png)

**Port security before**

![Port security before](screenshots/port-security-before.png)

**Telnet PC1 login**

![Telnet PC1 login](screenshots/telnet-pc1-login.png)

**Telnet PC2 login**

![Telnet PC2 login](screenshots/telnet-pc2-login.png)

**Web browser test**

![Web browser test](screenshots/web-browser-test.png)

---

## 👤 Author

**Maaz Khan**
CCNA Certified | Network Engineer
📍 Lower Dir, KPK, Pakistan
🔗 [LinkedIn](https://linkedin.com/in/maazkhanms) 

---

> *"Security is not a product, but a process." — Bruce Schneier*

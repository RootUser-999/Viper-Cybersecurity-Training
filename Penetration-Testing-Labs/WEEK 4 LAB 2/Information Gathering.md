
# Week 4 – Day 2 (Tuesday)
# Information Gathering – Footprinting & Reconnaissance

## 1. Information Gathering

Information gathering is the first stage of ethical hacking. It involves collecting information about a target domain, website, IP address, or network.

### Types of Information Gathering

**Active Reconnaissance**
- Directly interacts with the target.
- Includes activities such as pinging and traceroute.
- May generate traffic that can be detected by the target.

**Passive Reconnaissance**
- Collects information without directly interacting with the target.
- Uses third-party websites and publicly available sources.
- Helps gather information discreetly.

**Enumeration and Scanning**
- Used to identify available systems, services, and additional information.
- Can help discover information that is not immediately visible.

---

## 2. Finding the IP Address of a Domain

The following commands can be used to find the IP address associated with a domain.

### Method 1: Ping

```bash
ping -c 1 targetname
```

Sends one ping request and may display the resolved IP address.

### Method 2: Nslookup

```bash
nslookup targetname
```

Queries DNS to find the domain's IP address.

### Method 3: Host

```bash
host targetname
```

Displays DNS information associated with a domain.

### Method 4: Dig

```bash
dig targetname +short
```

Returns a short DNS response, commonly the resolved IP address.

**Note:** Ping is not always reliable for identifying a domain's IP because some systems block ICMP requests.

---

## 3. IP Geolocation

IP geolocation is used to identify the approximate geographical location associated with an IP address.

**Website:** https://www.ip2location.com/

It can provide information such as:
- Country
- Region
- City (approximate)
- ISP
- Network information

---

## 4. Tracing Network Packets

Traceroute helps identify the network path between your machine and a target IP address.

### Command

```bash
traceroute targetip
```

**Purpose:**
- Displays intermediate network hops.
- Helps understand the route to a destination.
- Can help identify network routing issues.

---

## 5. Domain Registration Information

WHOIS is used to retrieve publicly available domain registration information.

### Command

```bash
whois targetname
```

It may provide:
- Registrar information
- Registration and expiration dates
- Name servers
- Domain status
- Registrant information, when publicly available

---

## 6. IANA – Internet Assigned Numbers Authority

**IANA** stands for Internet Assigned Numbers Authority.

It coordinates important Internet resources, including:

- Global IP address allocation policies.
- DNS root zone management.
- Internet protocol parameters.
- Port number registries.

IANA coordinates these resources globally through the Internet numbering and naming systems.

### Regional Internet Registries

There are five Regional Internet Registries (RIRs):

1. AFRINIC
2. APNIC
3. ARIN
4. LACNIC
5. RIPE NCC

They manage and distribute IP address resources within their respective regions.

### PKNIC – Pakistan

PKNIC manages Pakistan's `.pk` country-code domain.

Website: https://www.pknic.net.pk/

### Domain Extensions

- `.com` – Commercial domains, commonly used internationally.
- `.pk` – Pakistan country-code domains.

Domain registration prices depend on the registrar, domain extension, and registration policies.

---

## 7. Passive Information Gathering – CentralOps

**Website:** https://centralops.net/co/

CentralOps provides online tools for collecting domain and network information.

Available checks include:

- Domain information
- Ping
- Traceroute
- Nslookup
- Dig

### Basic Procedure

1. Open the CentralOps website.
2. Select the required lookup tool.
3. Enter the target domain or IP address.
4. Run the lookup.
5. Review the returned information.

It allows information gathering through a third-party website without directly running each command from your own terminal.

---

## 8. Quick Command Revision

| Command | Purpose |
|---|---|
| `ping -c 1 targetname` | Sends one ping request |
| `nslookup targetname` | Queries DNS records |
| `host targetname` | Displays DNS information |
| `dig targetname +short` | Displays a short DNS response |
| `traceroute targetip` | Displays the network route |
| `whois targetname` | Retrieves domain registration information |

---

## Lab Conclusion

In this session, we studied information gathering and reconnaissance, including active and passive methods.

We practiced finding domain IP addresses, checking IP geolocation, tracing network routes, retrieving domain registration information, and exploring IANA, PKNIC, and CentralOps.

**Week:** 4  
**Day:** 2 – Tuesday

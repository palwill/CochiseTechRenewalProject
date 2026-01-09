# CochiseTechRenewalProject
On a Mission to End E-Waste
# Cochise Tech Renewal Project: VoIP Infrastructure & PBX Automation

**Project Status:** Complete  
**Platform:** Proxmox VE (LXC), Debian 12 (TurnKey Core)  
**Hardware:** Dell PowerEdge T320, Polycom SoundPoint IP 331, Netgear R6400v2 (DD-WRT)

## Mission
The **Cochise Tech Renewal Project** aims to reduce e-waste by engineering practical, modern solutions for retired enterprise hardware. This repository documents the deployment of a fully automated Voice over IP (VoIP) system using a source-compiled Asterisk 20 core and legacy endpoint hardware.

## Architecture
The system integrates disparate hardware components into a unified telephony network:
* **Server:** Lightweight Linux Container (LXC) running on Proxmox VE.
* **Transport:** Wireless Client Bridges (DD-WRT) link Ethernet-only phones in remote rooms (Kitchen, Bedroom) back to the central server.
* **Provisioning:** Centralized HTTP automation using DHCP Option 66.

## 1. Environment Initialization
We utilized **TurnKey Linux Core** for its minimal footprint. However, its custom repositories conflicted with the build tools required for Asterisk.

### Repository Fix
TurnKey's default sources were replaced with official Debian Bookworm mirrors to ensure dependency compatibility.

```bash
# Backup conflicting sources
mkdir /root/apt-backup
mv /etc/apt/sources.list.d/*.list /root/apt-backup/
```
# Apply standard Debian sources
```
nano /etc/apt/sources.list

deb http://deb.debian.org/debian bookworm main non-free-firmware
deb http://deb.debian.org/debian bookworm-updates main non-free-firmware
deb-src http://deb.debian.org/debian bookworm main non-free-firmware
deb-src http://deb.debian.org/debian bookworm-updates main non-free-firmware

apt-get clean && apt update

```
2. Compiling Asterisk 20 LTS

Asterisk is absent from standard Debian 12 repositories. I compiled version 20 LTS from source to enable the modern PJSIP stack.

# Dependencies
```
apt install -y build-essential git wget libedit-dev libuuid1 uuid-dev \
libjansson-dev libxml2-dev sqlite3 libsqlite3-dev libssl-dev ncurses-dev \
libncurses5-dev unzip
```
# Build
```cd /usr/src
wget [http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-20-current.tar.gz](http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-20-current.tar.gz)
tar xvf asterisk-20-current.tar.gz
cd asterisk-20*/
./configure --with-pjproject-bundled --with-jansson-bundled
make && make install
```

3. Configuration (PJSIP)

I utilized the PJSIP modular configuration to create templates for endpoints, reducing redundancy.
```
/etc/asterisk/pjsip.conf Snippet:
Ini, TOML

[transport-udp]
type=transport
protocol=udp
bind=0.0.0.0:5060

[endpoint_internal](!)
type=endpoint
context=from-internal
allow=g722
transport=transport-udp
auth=auth_user
aors=aor_user
```
4. Automation & Provisioning

Polycom phones require specific XML files. I developed a Bash script to generate these files dynamically for any number of extensions.

provisioning.sh:
```
Bash

#!/bin/bash
cd /var/www/html
phones=("101,(phone 1 MAC)" "102,(Phone 2 MAC)")
SERVER_IP="Local_Server_IP"

for phone in "${phones[@]}"; do
    IFS="," read -r EXT MAC <<< "$phone"
    MAC_LOWER=$(echo "$MAC" | tr '[:upper:]' '[:lower:]')

    # Generate Master Config via Heredoc
    cat <<EOF > "$MAC_LOWER.cfg"
<?xml version="1.0" standalone="yes"?>
<APPLICATION APP_FILE_PATH="" CONFIG_FILES="$MAC_LOWER-reg.cfg, time.cfg" ... >
</APPLICATION>
EOF

    # Generate Registration Config
    cat <<EOF > "$MAC_LOWER-reg.cfg"
    EOF
done
```

5. Network Glue

    DHCP Option 66: Configured on the router to broadcast local provisioning server ip address.

    Time Zone Fix: Created time.cfg to correct the endpoints to Arizona time (GMT-7).
 ```
   This configuration sets the time server to the US pool and hardcodes the offset for Arizona (Mountain Standard Time, no Daylight Savings):
   
   <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
    <polycomConfig xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="polycomConfig.xsd">
    <tcpIpApp>
    <tcpIpApp.sntp
      tcpIpApp.sntp.address="0.us.pool.ntp.org"
      tcpIpApp.sntp.gmtOffset="-25200"
      tcpIpApp.sntp.daylightSavings.enable="0"
    />
    </tcpIpApp>
    </polycomConfig>
```
  Wireless Bridging: Utilized DD-WRT "Client Bridge" mode to provide Ethernet connectivity over Wi-Fi.

Conclusion

This project demonstrates that legacy hardware, when paired with modern open-source software and automation, can provide enterprise-grade functionality. The final LXC container was converted to a Proxmox Template for rapid redeployment.

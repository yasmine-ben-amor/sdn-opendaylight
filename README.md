# SDN Network Control with OpenDaylight

Networks and virtualization project: the OpenDaylight SDN controller manages a small virtual network and blocks or allows traffic between two VMs through its REST API, without configuring any device by hand.

## Architecture

```
VM1 (10.0.1.10)  <->  s1 - r1 - s2 - r2 - s3  <->  VM2 (10.0.3.10)
                       \        |        /
                        OpenFlow control
                              |
            OpenDaylight Oxygen (REST API on port 8181)
```

- 3 Open vSwitch bridges connected to the controller (`is_connected: true`, `tcp:127.0.0.1:6653`).
- Routers r1 and r2 are Linux network namespaces linked with veth pairs.

## What was done

1. **Install:** OpenDaylight Oxygen with Java 8, Karaf features, RESTCONF API answering on `/restconf`.
2. **Connect:** the Open vSwitch switches join the controller.
3. **Control:** a REST call pushes a `drop` flow (priority 500) on switch s2 to block VM1 → VM2, then a `DELETE` restores traffic.
4. **Automate:** `acl.sh block | unblock` sends the same REST calls in one command.
5. **Persistence:** Netplan on the VMs, systemd services for OpenDaylight and the routers.

## Results

- Normal traffic: VM1 → VM2 with 0% loss, `TTL=62` (two routers crossed), hops 10.0.1.1 → 10.0.12.2 → 10.0.3.10.
- With the rule: VM1 → VM2 blocked while the gateway stays reachable; after `DELETE`, the ping works again.

## Technologies

OpenDaylight, Open vSwitch, OpenFlow, RESTCONF / REST API, curl, Linux namespaces, VirtualBox, Netplan, systemd, Bash.

## Presentation

[docs/presentation.pdf](docs/presentation.pdf) (in French)

## Screenshots

**Installing Java 8 and tools**

![Installing Java 8 and tools](screenshots/01-installing-java-8-and-tools.png)
![Installing Java 8 and tools](screenshots/02-installing-java-8-and-tools.png)
![Installing Java 8 and tools](screenshots/03-installing-java-8-and-tools.png)
![Installing Java 8 and tools](screenshots/04-installing-java-8-and-tools.png)
![Installing Java 8 and tools](screenshots/05-installing-java-8-and-tools.png)
![Installing Java 8 and tools](screenshots/06-installing-java-8-and-tools.png)

**Downloading OpenDaylight Oxygen**

![Downloading OpenDaylight Oxygen](screenshots/07-downloading-opendaylight-oxygen.png)
![Downloading OpenDaylight Oxygen](screenshots/08-downloading-opendaylight-oxygen.png)

**First start of Karaf and feature installation**

![First start of Karaf and feature installation](screenshots/09-first-start-of-karaf-and-feature-installation.png)
![First start of Karaf and feature installation](screenshots/10-first-start-of-karaf-and-feature-installation.png)

**Testing the RESTCONF API**

![Testing the RESTCONF API](screenshots/11-testing-the-restconf-api.png)

**Starting OpenDaylight automatically**

![Starting OpenDaylight automatically](screenshots/12-starting-opendaylight-automatically.png)

**SSH access and building the virtual network**

![SSH access and building the virtual network](screenshots/13-ssh-access-and-building-the-virtual-network.png)
![SSH access and building the virtual network](screenshots/14-ssh-access-and-building-the-virtual-network.png)
![SSH access and building the virtual network](screenshots/15-ssh-access-and-building-the-virtual-network.png)

**Persistent routers (systemd service)**

![Persistent routers (systemd service)](screenshots/16-persistent-routers-systemd-service.png)

**Persistent IP addresses on VM1 and VM2 (Netplan)**

![Persistent IP addresses on VM1 and VM2 (Netplan)](screenshots/17-persistent-ip-addresses-on-vm1-and-vm2-netplan.png)
![Persistent IP addresses on VM1 and VM2 (Netplan)](screenshots/18-persistent-ip-addresses-on-vm1-and-vm2-netplan.png)
![Persistent IP addresses on VM1 and VM2 (Netplan)](screenshots/19-persistent-ip-addresses-on-vm1-and-vm2-netplan.png)
![Persistent IP addresses on VM1 and VM2 (Netplan)](screenshots/20-persistent-ip-addresses-on-vm1-and-vm2-netplan.png)
![Persistent IP addresses on VM1 and VM2 (Netplan)](screenshots/21-persistent-ip-addresses-on-vm1-and-vm2-netplan.png)

**Test 1: ping to the gateway**

![Test 1: ping to the gateway](screenshots/22-test-1-ping-to-the-gateway.png)

**Test 1: ping VM1 to VM2 through s1, r1, s2, r2, s3**

![Test 1: ping VM1 to VM2 through s1, r1, s2, r2, s3](screenshots/23-test-1-ping-vm1-to-vm2-through-s1-r1-s2-r2-s3.png)

**Test 1: proof of the 3 hops**

![Test 1: proof of the 3 hops](screenshots/24-test-1-proof-of-the-3-hops.png)

**Test 2: drop rule (drop.json)**

![Test 2: drop rule (drop.json)](screenshots/25-test-2-drop-rule-drop-json.png)
![Test 2: drop rule (drop.json)](screenshots/26-test-2-drop-rule-drop-json.png)

**Test 2: pushing the rule to OpenDaylight (openflow:2 = switch s2)**

![Test 2: pushing the rule to OpenDaylight (openflow:2 = switch s2)](screenshots/27-test-2-pushing-the-rule-to-opendaylight-openflow-2.png)

**Test 2: flow table of switch s2**

![Test 2: flow table of switch s2](screenshots/28-test-2-flow-table-of-switch-s2.png)

**Test 2: VM1 to VM2 blocked**

![Test 2: VM1 to VM2 blocked](screenshots/29-test-2-vm1-to-vm2-blocked.png)

**Test 2: the gateway is still reachable**

![Test 2: the gateway is still reachable](screenshots/30-test-2-the-gateway-is-still-reachable.png)

**Test 3: removing the rule, traffic allowed again**

![Test 3: removing the rule, traffic allowed again](screenshots/31-test-3-removing-the-rule-traffic-allowed-again.png)
![Test 3: removing the rule, traffic allowed again](screenshots/32-test-3-removing-the-rule-traffic-allowed-again.png)

**Automation script (acl.sh)**

![Automation script (acl.sh)](screenshots/33-automation-script-acl-sh.png)
![Automation script (acl.sh)](screenshots/34-automation-script-acl-sh.png)
![Automation script (acl.sh)](screenshots/35-automation-script-acl-sh.png)


---
**Author:** Yasmine Ben Amor, Network and Systems Engineering student, ISIMA Mahdia (2026)

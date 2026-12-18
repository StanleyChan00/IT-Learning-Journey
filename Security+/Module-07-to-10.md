# Module 7 - Resiliency and Site Security Concepts 

## Asset Management

### Asset Tracking

Assets, asset specs, as well as asset ownership needs to be tracked. 

If an asset goes missing, we need to be able to see exactly what is missing as well as understand the overall context of that asset. Tracking is how we do so.

It can be done manually by logging each asset or by using network scanners like NMAP.

Asset management software solutions that handle all of this are also offered, such as Lansweeper or ManageEngine

**Configuration Management Database(CMDB):** This is essentially service that provides a platform that acts as a repo for assets, configurations, infrastructure layout, etc. 

**Mobile Device Management(MDM):** Intune, Hexnode, etc. 

**Cloud Asset Discovery:** Asset discovery, tracking, and management specifically for cloud environments, such as AWS Config or Azure Resource Graph

### Backups

Backups are absolutely imperative for protecting against unexpected events or the accidental loss/destruction of data. They achieve availability as well as integrity of the CIA triad. 

At scale, data requires continuous, recurring, and automatic backups. On top of this, they require the following:

* Backups need to be quickly recoverable to restore data in case of data failure at any moments notice
* Support for backups of various environments including on-prem servers, the cloud, VMs, etc.
* Optimization of storage space of the backups through data deduplication as well as data compression.
* Ransomware protection and data encryption
* Alerts, monitoring, and management tools for these data backups(For example, alerts of systems not being backed up in X days)

#### Snapshots:

To review, snapshots are just "pictures" of a system that can be rolled back to. 

We have: 

* VM Snapshots
* File System Snapshots such as a ZFS or BTRFS Snapshot
* Storage Area Network(SAN) Snapshots

A SAN is a network which connects to a centralized storage to use as a disk. For example, we may have 3 servers running. A SAN would have all those 3 servers connected to a centralized storage system allowing those servers to access that storage and store their data onto it. 

They use "Block-level storage" meaning that the storage allocated to each server are allocated with fixed sized units called blocks. These blocks of storage appear as a virtual hard drive to each server to access and use as they please. The identifier for an aggregated amount of blocks, creating a disk would be called a LUN(Logical Unit Number).

### Secure Data Destruction

There is:

1) Asset Disposal/Decomissioning
2) Sanitization - Just deleting data does not destroy it. Forensics can still recover it. A software is used to securely wipe the disk and ensure it is unrecoverable.
3) Destruction - 4 types: Incinerate, Shred, Drilling, and Degaussing(Eliminating the magnetic field of a disk) alongside sanitation. 

There can also be a certification that may be obtained to display that confidential data has been securely destroyed and disposed of. 

## Redundancy Strategies 

Have 2 of everything as well as backups of everything so that operations can continue or quickly resume in case anything critical is disrupted.

**Hot Standby vs Cold Standby Backups:** 

Hot standbys are actively running and are ready at any point in case of an immediate failure. However they are more expensive.

Cold standbys are cheaper but are powered down and only kicks in when the failure actively occurs. 

Continuity of Operations Plans(COOP): Plans to ensure that operations can continue after there is a disruption. Backups play a critical role in this. 

**Capacity Planning:** The assessment of current and future resource requirements to ensure they meet the needed amounts for their business objectives. 

### Capacity Planning Risks

The following are some of the risks of not properly planning for capacity. 

* People Risks - Need to plan for the amount of people in your company. Could be budget, machines, licenses, bandwidth, firewall, etc. 
* Cross-Training - Requires Staff members to understand or have a general idea of the other staff's jobs and responsibilities. If other people are suddenly no longer in the company or unavailable, you need to have other people be able to fill in so their responsibilities can be adapted or filled in. 
* Remote work Plans - Have some sort of plan so that staff can work from home in case of an emergency like Covid-19
* Alternative Reporting Structures - Need to plan to have staff be able to report to someone in case their main reporting manager is unavailable.
* Changes in Workforce Capacity - Need to plan for rapid sudden changes in workforce whether it be a reduction or increase
* Rapid Hiring - Hiring occuring too rapidly can be an issue. For example, who will train them all? Who will they be shadowing?
* Layoffs - This is also an issue especially in regards to access control and identity management. They all needed to be offboarded correctly to ensure they do not have access to things they should not have access to anymore

### Power Redundancy

These are some of what's used to ensure power can continue flowing if there is a power outage. 

* Dual Power Supplies
* Managed Power Distribution Units(PDUs)
* Batter Backups and Uninterruptible Power Supplies(UPSs)
* Generators

## Deception Technologies 

This is tech that's used to "bait" attackers attempting to gain access into our environments. This increases the cost, time, and resources of the attacker attempting to access our systems. It also has the possibility of being able to catch the attacker or give us information on the attacks.  Here are some of the technologies:

* Honeypots - This is a fake system meant to lure attackers
* Honeynets - This would be a fake network of systems. If a honeypot were the server, a honeynet would be the "fake" network of that server
* Honeyfiles - A fake file placed somewhere where an attacker may attempt to access 
* Honeytokens - Fake data or credentials
* Fake telemetry - Fake activity/information. For example, fake network traffic which an attack may see and think to be a vulnerability 

# Module 8 - Vulnerability Management 

## Device & OS Vulnerabilities

### Types of Vulnerabilities 

* Legacy Systems 
* End-of-Life(EOL) Systems - Systems that are retired and no longer supported.
* Firmware Vulnerabilities - Wrong, malicious, or outdated firmware being installed
* Virtualization Vulnerabilities - Leaking from the VM to the host and possible other VMs.
* Applications 

**Zero-Day Vulnerabilities:** Vulnerabilities that are just discovered and exploited before it's known or before there is any time to protect against it.

**Misconfiguration Vulnerabilities:** Weak or poorly done configurations that are open to attack. Examples - having the default Username/Passwords or IP address of the router. Open ports or unused services, etc... 

**Cryptographic Vulnerabilities:** Weaknesses in cryptographic solutions 

**Sideloading:** Downloading an application on a device from somewhere other than its official app store 

**Rooting:** Jailbreaking but on Android

**Jailbreaking:** Removing the restrictions on an iPhone and gaining elevated access to the device

**Race Condition:** A vulnerability that occurs when an two or more processes occur at the same time or in an incorrect order. For example, if someone has $100 in their bank account and 2 transactions happen at the exact same time to withdraw $80, both transactions will check the balance and believe there to be enough money. However, they execute at the same time and thus $160 gets withdrawn despite only having $100 in the account. This example would be a **time-of-check to time-of-use(TOCTOU)** vulnerability. 

#### Memory Injections Vulnerabilities:

These are vulnerabilities in which temporary data is manipulated to change how a program behaves. The data being processed can be altered, the app could be caused to crash, and scripts could be executed.

Here are a few ways in which memory injections can happen:

* **DLL(Dynamic Link Library) Injection:** A DLL is just a file with different sets of codes that can be used. 
* **Buffer Overflow:** Overflowing the limit of the amount of data a memory can use. This can crash the application, corrupt the data, or potentially execute unauthorized code depending on the system and exact method used
* **Code Injection:** Injecting code into the application and causing it to execute

## Vulnerability Scanning

This is done by software which scans a system looking to detect vulnerabilities like missing patches, outdated software, open ports, weak configurations, etc.

Here are some of the scanners used:

* Nessus
* Qualys
* OpenVAS
* Nexpose(Rapid 7)

### Penetration Testing

* Black Box Testing = Unknown Environment Testing. 
* White Box Testing = Known Environment Testing. 
* Grey Box Testing = Partially Known Environment

There are also bug bounties and auditing. Bug Bounties are when the company gives a reward if you can find a bug or weakness in a system. 

## Below the Surface Web

* **Deep Web:** Any part of the web that is not indexed by a search engine like bank account portals
* **Dark Web:** Intentionally hidden parts of the web that requires specialized software or configurations to access. 
* **Dark Net:** The underlying network infrastructure that traverses the dark web


# Module 9 - Evaluate Network Security Capabilities 

## Guidelines & Frameworks

**Center for Internet Security:** Nonprofit organization that provides the standards for the best practices in the cybersecurity industry 

**National Institute of Standards and Technology(NIST):** A non-regulatory agency within the US Department of Commerce that comparatively provides broad **frameworks** in managing risk as opposed to the specific technical details of CIS.

**Security Technical Implementation Guides(STIG):** Developed by the US Defense Information Systems Agency(DISA) and also provides the best practices in the industry similar to CIS but are required government security configurations in specific environments

**Vendor provided guidance:** Specific guidances and configurations recommended by the vendor.

### Screen Subnets/Demilitarized Zone(DMZ)

This is the public facing network segment that sits between the internal network and the internet. This is done to isolate our networks properly and segment publicly accessible servers from our internal networks.

For example, a company may have a web server that they want the public to access. In this case, people outside the company needs to be able to access it.

However we do not want it on the same network as the company's internal servers, file server, or databases. In that case, we separate it from our internal network which is protected by its own internal firewall. This web server sits in the DMZ as a segmented network facing the public with an external firewall that filters traffic to this DMZ network. 

## IPS/IDS Methods

### Signature-Based

This type of detection/prevention looks for known attack signatures/patterns.

For example, it may detect a brute force attack which would be the pattern of a high number of failed login attempts within a short time frame. It may detect specific known malware signatures, etc.

### Anomaly-Based 

This is different from signature-based in that it looks at the default of a system and gets alerted when something abnormal happens relative to that default, hence why it's an "anomaly."

For example, an employee usually logs in and works betweeen 9am-5pm. However, there appears to be a login at 3am.

This would be an anomaly as it is unusual for that employee to be logging into his account at 3 in the morning. This could also be unusual login locations like a login from California when the user lives in Texas.

**Web Filtering:** Controls access to websites based off an organization's policies. 

For example, they may prevent access to social media sites(as a category or individually specify targeted sites) or they may block inappropriate sites. It may also be used to prevent phishing or malware-infected sites as a security precaution and more. 

# Module 10 - Assess Endpoint Security Capabilities

(Note-taking was not needed for this module)







# Module 11 - Enhance Application Security Capability

## Secure Protocols

### Unsecure Protocol Replacements:

Here are unsecure protocols and their secure alternatives:

* Telnet(Port 23) -> SSH(Port 22)
* HTTP(Port 80) -> HTTPS(Port 443)
* FTP(Port 20(Data) + 21(Control) -> SFTP(Port 22) or FTPS(Port 990/989)
* LDAP(Port 389) -> LDAPS(Port 636)
* POP3(Port 110) -> POP3S(Port 995)
* IMAP(Port 143) -> IMAP(Port 993)
* SMTP(Port 25) -> SMTPS(Port 465 Implicit TLS or Port 587 - STARTTLS)


### Transport Layer Security/Secure Sockets Layer(TLS/SSL)
'TLS is the main modern protocol used to encrypt communications over networks like HTTPS, VPNs, email, etc...

TLS 1.3 is the current recommended version while TLS 1.2 should be considered the minimum used. SSL 2.0/3.0 should be completely disabled and not in use as SSL itself is obsolete. 

Despite the name. SSL Certificates which verifies a website's identity, use TLS not SSL. 

### Directory Services

LDAP(Lightweight Directory Access Protocol - Port 389) - This is the protocol many directory services like Active Directory use for communicating between machines to look up/manage data. 

LDAPS would be immediate secure version at port 636 which starts with TLS. 

LDAP(Port 389) + STARTTLS connects to the normal LDAP port with cleartext but switches to TLS afterwards once the client and server agree to it, which encrypts the rest of the session.  

### File Transfer Protocols

FTP allows transfers of files between a client and a server. Port 21 are for commands(logins, directory traversals, etc) while port 20 is for the actual data. 

SFTP is the secure alternative at Port 22. However, it's not FTP + encryption. Instead, it uses SSH. We can remember this by seeing the `S` at the **beginning** of `SSH` and match it to the `S` at the beginning of `SFTP`

This is different than FTPS, which has the `S` at the **end**. FTPS is regular FTP but with TLS encryption, hence why it uses 2 ports as well(Port 990/989)

SCP runs over SSH as well using port 22 to copy files from one machine onto another. 

### Email

SMTP(Port 25) is the protocol which sends mail from server to server. 

POP3(Post Office Protocol Version 3 - Port 110) is the protocol used to retrieve email from a server, usually downloading it to our device and deleting it off the server. POP3S is the secure version at port 995.

IMAP(Port 143) retrieves email by syncing the server and the device. IMAPS is the secure version at port 993. 

## Data Loss Prevention(DLP)

DLP is the detection of sensitive data being leaked as well as the action taken when that occurs.

Conditions are met that detect sensitive data types being leaked and an action is taken to remediate that leak.

For example, personal credit card data could be detected in an email. The action may be as simple as notifying the user or blocking the action. It depends on the administrative organization.

This can be detected in just email or organization wide like in Microsoft 365. M365 has 300+ data types that can be detected


# Module 12 - Alerting and Monitoring Concepts

## Incident Response Steps

1) Preparation
2) Detection
3) Analysis
4) Containment
5) Eradication
6) Recovery
7) Lessons Learned

## Digital Forensics Preservation 

Evidence in this digital context needs to be kept tightly controlled as any alterations or evidence of alterations can have disastrous judicial effects. Any indications of alterations can have all the evidence be tossed out in the court of law, inadmissible as evidence. 

**Volatile Data:** Data which goes away when power is gone like RAM
**Non-Volatile Data:** The opposite of the above. This would be like Hard Disk storage.
**Metadata:** Data describing other data like file creation date. 
**Live vs Dead Acquisition:** Live is collecting evidence while the system is running while dead is collecting evidence after the system has been shut down. 

### Order of Volatility(OOV):

This is the order in which evidence should be collected, prioritizing the most volatile data first. An example of this would be:

1) CPU registers and cache
2) RAM
3) Active network connections and processes
4) Temporary file systems
5) Hard drives and SSDs
6) Remote logs and monitoring data
7) Archived and backup media

### Chain of Custody:

A collection of records tracking the handling of evidence. It establishes a record of who collected, stored, accessed, transferred, analyzed, or otherwise handled the data. 

It can include information like the individual associated with the action, dates and times, locations, descriptions of the evidence, and more 

This maintains evidence of the integrity of the handling. 

### Forensic Imaging:

This creates a copy of the data bit-by-bit preserving all the hidden data not usually seen in regular backups. Remnants of deleted data can be preserved here and more

On top of this, it allows forensic analyst to examine the copy instead of the original, which allows for more freedom. 

**Write Blocker:** This is a software or hardware mechanism that prevents any changes or alterations to data during the acquisition of the evidence which helps maintain integrity.

Hashing and checksums are also used to verify the data was not altered. 

## Security Information and Event Management(SIEM)

SIEMs aggregate and analyze the logs from many sources and uses them to generate alerts of potential malicious activity,  which a human will then investigate to separate the false positives from the real ones. 

These SIEMs can be software like Splunk or Elastic. They can also be a physical hardware device or a cloud service.

### SIEM Log Collection Methods

These are the 3 methods used by SIEMs to collect log data:

1) **Agent-Based:**This has an agent being deployed on the direct endpoint machine that is being monitored. This agent will constantly be running in the background of that machine collecting and filtering data, which it then will forward to the SIEM for analysis. It also uses resources from the host machine to operate.
2) **Listener/Collector:** Here, the device being monitored will send its logs to the "Listener/Collector" which will either be part of the SIEM itself or another intermediary which sends it to the SIEM. Network devices like firewalls or switches will often collect and send logs this way as agents can't be installed on them.
3) **Sensor:** This has an external monitoring device that constantly watches traffic and generates its own logs which will be sent to the SIEM. This would be like an IPS/IDS.

**Heartbeat/Availability Monitoring:** This is when the method being used to collect the logs sends regular messages to the SIEM to let it know that it is active and not down. This is like Uptime Monitoring for the collection method

**NetFlow/IPFIX:** NetFlow is protocol made by CISCO which creates summaries of packets that include metadata like source/destination IPs, ports, protocols, etc.  IPFIX is the more modern, open-source version.


# Module 13 - Analyze Indicators of Malicious Activity 

## Types of Malware
Malware is a broad term that encompasses multiple classifications. Here are some of the types of Malware:

### Viruses
This is an infected file that runs when the file or program is executed.

Viruses need a host file and usually user interaction(For the program to be executed on the system)

### Worms
This is a self replicating malware. In this context, the worm can infect one computer and will automatically spread to other vulnerable devices on that network.

Compared to viruses, it does not need a host file nor does it need user interaction to spread. In essence, the core distinguishing element of worms is that it spreads on its own. 

### Trojans 
As the name implies, this is malware that appears to be a legitimate program. 

This appearance causes users to think it's safe to download. When they install the software, the malware then gets activated and infects the system.

### Backdoor Malware
Backdoors are alternative entry paths used by attackers to gain access into a system without using the main authentication entry path. 

Backdoor malwares are malware that gives an attacker access to this "backdoor" so that can bypass the normal authenticated path into the system. 

### Remote Access Trojan(RAT)
RATs are malware that gives an attacker complete control over your system. Like a trojan they appear harmless but once activated and installed, the attacker now is able to remotely control your computer so long as you've got internet access and the device is online. 

### Bots/Botnets
Botnets are a collection of compromised machines(bots) infected with malware that an attacker controls. At this point, the attacker can use these mass number of devices to achieve any goal he desires.

For example, he may use all these bots to flood a website and thus "DDOS" it. They could also use the combined processing power to crack passwords and more. 

### Ransomware
This type of attack gains access to your data or files. Once they do, they encrypt the data and lock you out from it, blocking your access to your own data. 

At this point, they demand "ransom" or a payment from you in exchange for your data back. They may also threaten to leak the data they stole. 

### Crypto-Malware
This is also called Cryptojacking/cryptomining.

This type of malware uses the resource on the victim's machine to mine crypto. 

### Rootkit
Rootkits are malware that's designed to hide malicious code or programs inside a machine.

For example, a user may run a scan on the device asking the OS if there is anything malicious. The OS will scan the machine, detect malicious code, and then send this response to the user. 

The rootkit, however, will intercept this message to the user. It will then remove any indications of suspicious activity and delivers this sanitized response back to the user.

Therefore, in the user's eyes, the system is all good with no malicious activity detected despite the scan being positive for malware.

### Logic Bombs
A logic bomb is malware that stays asleep and does not trigger unless specific conditions are met.

For example, an employee of a company may plant a logic bomb in a company's system. He will code the logic bomb to go off IF it detects the signals of the employee getting terminated(like the user account getting disabled).

Once the employee gets fired and the conditions get met, the logic bomb will go off. 
### Potentially Unwanted Programs/Applications(PUPs/PUAs) 

These are programs or extensions that may have been installed alongside a legitimate application the user is downloading. They are not necessarily malicious and are usually just optional extensions or add-ons of a legitimate program.

However, they may make unwanted alterations to other programs, display unwanted adds, add extra features that are also unwanted, or simply do nothing at all despite consuming the machine's resources. 

This is also called Grayware, similar to Graymail. 

## Tracking

**Cookies:** Cookies were covered previously [here](../TryHackMe/Pre-Security/Module-3-Web.md#cookies)

**Supercookies:** These are cookies but more "persistent". They are harder to delete, block, or detect than regular cookies.

**Beacons:** These are single pixel images that are invisible to us but are placed in emails, websites or otherwise as a method to collect metadata and other tracking information.

### Adware
Essentially PUPs/bloatware that result in unwanted advertisements, browser extensions, add ins, or browser settings alterations 

### Spyware
Software that secretly monitors and records your activity, collecting personal information, login credentials, browsing habits, and other valuable data.

### Keyloggers
This is software that secretly records everything you do using your keyboard. Thus, they can collect all the messages that you send, bank credentials and other login information, as well as any other sensitive data you type out. 






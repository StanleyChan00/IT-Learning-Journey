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

# Module 13 - Analyze Indicators of Malicious Activity 

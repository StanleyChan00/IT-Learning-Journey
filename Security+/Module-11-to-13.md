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

# Module 12 - Alerting and Monitoring Concepts







# Module 13 - Analyze Indicators of Malicious Activity 

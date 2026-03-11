# Brute Force Attack Incident Response Playbook

## Description

A brute force attack occurs when an attacker attempts multiple password combinations to gain unauthorized access to a system or service.

This type of attack commonly targets services such as:

- SSH
- RDP
- Web login panels
- Email services

## Detection

Common indicators of a brute force attack include:

- Multiple failed login attempts
- Repeated authentication failures
- Login attempts from a single suspicious IP address
- Rapid login attempts within a short time

Example Linux log location:

/var/log/auth.log

Example log entry:

Failed password for invalid user admin from 192.168.1.50 port 44512 ssh2

## Analysis

Steps for investigation:

1. Identify the attacking IP address
2. Count the number of failed login attempts
3. Identify which accounts are being targeted
4. Check if any login attempt was successful

Example command used by analysts:

grep "Failed password" /var/log/auth.log

## Containment

Immediate actions:

- Block the attacking IP address using firewall rules
- Temporarily disable compromised accounts
- Enable account lockout policies

## Recovery

After containment:

- Reset affected user passwords
- Review system logs for further suspicious activity
- Monitor authentication attempts

## Prevention

Security measures to prevent brute force attacks:

- Enable Multi-Factor Authentication (MFA)
- Implement account lockout policies
- Monitor authentication logs
- Use intrusion detection systems
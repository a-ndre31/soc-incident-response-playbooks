# SSH Brute Force Log Analysis

## Overview

This document describes how a SOC analyst can detect and analyze SSH brute force attacks using system logs.

SSH brute force attacks occur when attackers attempt multiple password combinations to gain unauthorized access.

## Log Location

In Linux systems, authentication logs are usually stored in:

/var/log/auth.log

## Example Log Entry

Failed password for invalid user admin from 192.168.1.50 port 44512 ssh2

## Indicators of Attack

Common indicators include:

- Multiple failed login attempts
- Repeated login attempts from the same IP
- Attempts targeting multiple user accounts
- High number of login attempts in a short period of time

## Investigation Steps

Step 1: Identify failed login attempts

Example command:

grep "Failed password" /var/log/auth.log

Step 2: Identify attacking IP addresses

Example command:

grep "Failed password" /var/log/auth.log | awk '{print $11}'

Step 3: Count number of attempts per IP

Example command:

grep "Failed password" /var/log/auth.log | awk '{print $11}' | sort | uniq -c | sort -nr

## Response Actions

If a brute force attack is detected:

- Block the attacking IP address
- Enable firewall protection
- Implement account lockout policies
- Monitor authentication logs

## Tools Used by SOC Analysts

Common tools used in log analysis include:

- SIEM platforms
- Intrusion Detection Systems
- Log monitoring tools
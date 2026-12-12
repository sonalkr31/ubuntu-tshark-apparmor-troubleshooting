# ubuntu-tshark-apparmor-troubleshooting
A practical Linux security case study investigating TShark permission denials, AppArmor mandatory access control, DNS packet analysis, SHA-256 evidence integrity and least-privilege security remediation on Ubuntu ARM64.
# Troubleshooting TShark Permission Denied on Ubuntu

### An AppArmor Investigation and Least-Privilege Remediation

## Project Overview

While building my cybersecurity home laboratory, I encountered an unexpected permission issue while analyzing DNS network traffic.

I successfully captured network packets using tcpdump and saved them in a PCAP file. However, when I attempted to open the same file using TShark, I received a permission denied error.

The unusual part was that the file existed, belonged to my user account and had valid Linux file permissions.

Even running TShark with sudo did not resolve the problem.

Instead of disabling security controls or granting unrestricted permissions, I investigated the underlying cause.

The investigation confirmed that AppArmor was preventing TShark from reading the packet capture. I implemented a narrowly scoped local security policy, reloaded the affected profile and successfully analyzed the captured traffic without root privileges.

This repository documents the complete investigation, technical concepts, commands, observed results, remediation and validation process.

## 1. Project Objectives

- Understand Linux file ownership and permissions.
- Investigate application-specific access restrictions.
- Understand Discretionary Access Control and Mandatory Access Control.
- Investigate AppArmor security profiles.
- Analyze Linux kernel audit logs.
- Capture and analyze DNS network traffic.
- Verify digital evidence integrity using SHA-256.
- Implement a least-privilege security policy.
- Validate remediation without disabling security controls.
- Develop an evidence-based troubleshooting methodology.

## 2. Laboratory Environment

| Component | Configuration |
|---|---|
| Host operating system | macOS |
| Host architecture | Apple Silicon ARM64 |
| Virtualization platform | UTM with QEMU |
| Guest operating system | Ubuntu 26.04.1 LTS |
| Guest architecture | aarch64 |
| Virtual CPUs | 4 |
| Available guest memory | Approximately 3.3 GiB |
| Virtual disk | 64 GB |
| Network mode | Emulated VLAN |
| Network adapter | VirtIO |
| Network interface | enp0s1 |
| Guest IPv4 address | 10.0.2.15/24 |
| Default gateway | 10.0.2.2 |
| DNS resolver | 10.0.2.3 |
| Firewall | UFW |
| Application security framework | AppArmor |
| Packet capture tool | tcpdump |
| Protocol analyzer | TShark 4.6.4-1 |

The virtual machine was previously configured to provide IPv4 connectivity through the macOS host while a VPN was active.

## 3. Network Architecture

```text
Ubuntu ARM64 Virtual Machine
       10.0.2.15/24
             |
       Interface enp0s1
             |
     QEMU Virtual Network
       Gateway: 10.0.2.2
       DNS:     10.0.2.3
             |
         macOS Host
             |
      External Network
```

All packet capture exercises were conducted inside my own authorized virtual laboratory.

## 4. Tools Used

| Tool | Purpose |
|---|---|
| tcpdump | Capture and inspect network packets |
| TShark | Decode network protocols and extract structured fields |
| dig | Generate and investigate DNS queries |
| file | Identify file formats |
| ls | Inspect file permissions and ownership |
| namei | Inspect permissions along a filesystem path |
| id | Inspect user and group identities |
| aa-status | Inspect AppArmor profile status |
| journalctl | Investigate system and kernel logs |
| apparmor_parser | Compile and reload AppArmor policies |
| sha256sum | Generate and verify evidence checksums |

The following commands can be used to install the relevant tools on Ubuntu:

```bash
sudo apt update
sudo apt install tcpdump tshark dnsutils apparmor-utils
```

## 5. Laboratory Preparation

Create an organized project directory:

```bash
mkdir -p ~/Cybersecurity-Lab/01-Home-Lab/{configs,docs,logs,screenshots,tests,diagrams,github,notes,scripts}
```

Enter the project directory:

```bash
cd ~/Cybersecurity-Lab/01-Home-Lab
```

Keeping configuration files, logs, screenshots and tests in separate directories makes technical investigations easier to reproduce and document.

## 6. Capturing DNS Network Traffic

Identify the available network interfaces:

```bash
sudo tcpdump -D
```

The primary virtual network interface in my laboratory was:

```text
enp0s1
```

Start a DNS packet capture:

```bash
sudo tcpdump -i enp0s1 -nn -s 0 \
-w logs/day01-dns-capture.pcap \
'host 10.0.2.3 and port 53'
```

### Command Explanation

| Argument | Meaning |
|---|---|
| sudo | Execute with the privileges required for live packet capture |
| -i enp0s1 | Select the network interface |
| -nn | Disable address and port name resolution |
| -s 0 | Use a large default snapshot length |
| -w | Write captured packets to a file |
| host 10.0.2.3 | Match traffic involving the virtual DNS resolver |
| port 53 | Match conventional DNS traffic |

The capture filter limits collection to relevant traffic involving the laboratory DNS resolver.

In a second terminal, generate three DNS queries:

```bash
dig @10.0.2.3 example.com A
dig @10.0.2.3 example.com AAAA
dig @10.0.2.3 example.com MX
```

These requests investigate:

- A records: IPv4 addresses.
- AAAA records: IPv6 addresses.
- MX records: Mail exchange information.

Stop the packet capture using Ctrl+C.

The resulting file contained six DNS packets: three requests and three responses.

## 7. Initial Problem

I attempted to analyze the saved capture using TShark:

```bash
tshark -r logs/day01-dns-capture.pcap
```

The following error occurred:

```text
tshark: You don't have permission to read the file
"logs/day01-dns-capture.pcap".
```

I also attempted to read the capture with sudo.

TShark displayed a warning about running as root, followed by another permission denial.

This indicated that elevated privileges alone were not sufficient to resolve the problem.

## 8. Troubleshooting the Working Directory

During the initial investigation, I encountered a separate error:

```text
The file "logs/day01-dns-capture.pcap" doesn't exist.
```

I was executing the command from my home directory rather than the project directory.

Relative paths are interpreted from the current working directory.

I corrected this using:

```bash
cd ~/Cybersecurity-Lab/01-Home-Lab
pwd
ls -lh logs/
find . -type f -name "*.pcap"
```

Observed result:

```text
./logs/day01-dns-capture.pcap
```

This confirmed that the file existed.

An alternative is to provide an absolute path:

```bash
tshark -r "$HOME/Cybersecurity-Lab/01-Home-Lab/logs/day01-dns-capture.pcap"
```

Correcting the working directory resolved the file-not-found error, but the permission denial remained.

## 9. Investigating User Identity

I checked my current identity:

```bash
whoami
id
```

Relevant output:

```text
kumar

uid=1000(kumar)
gid=1000(kumar)
```

The current user owned the packet capture.

The id command also displays supplementary group memberships, which can influence access to files and system resources.

## 10. Investigating Linux File Permissions

I inspected the packet capture:

```bash
ls -lh logs/day01-dns-capture.pcap
```

Observed output:

```text
-rw-r--r-- 1 kumar kumar 695 day01-dns-capture.pcap
```

### Output Interpretation

| Field | Meaning |
|---|---|
| - | Regular file |
| rw- | Owner can read and write |
| r-- | Group can read |
| r-- | Other users can read |
| kumar | File owner |
| kumar | File group |
| 695 | File size in bytes |

The numeric permission mode was 644.

Linux assigns numeric values to basic permissions:

- Read = 4
- Write = 2
- Execute = 1

Therefore:

- Owner: 4 + 2 = 6.
- Group: 4.
- Others: 4.

According to ordinary filesystem permissions, my account had sufficient read access.

Changing the file permissions to 777 would have been unnecessary and would have weakened the security of the file.

## 11. Investigating Parent Directory Permissions

Even when a file is readable, a user needs execute permission on its parent directories to traverse the filesystem path.

I inspected the complete path using:

```bash
namei -l "$HOME/Cybersecurity-Lab/01-Home-Lab/logs/day01-dns-capture.pcap"
```

Observed output:

```text
drwxr-xr-x root  root  /
drwxr-xr-x root  root  home
drwxr-x--- kumar kumar kumar
drwxrwxr-x kumar kumar Cybersecurity-Lab
drwxrwxr-x kumar kumar 01-Home-Lab
drwxrwxr-x kumar kumar logs
-rw-r--r-- kumar kumar day01-dns-capture.pcap
```

The current user had sufficient directory traversal permissions.

This ruled out ordinary parent directory permissions as the cause of the observed denial.

## 12. Validating the PCAP File

I checked the capture file format:

```bash
file logs/day01-dns-capture.pcap
```

Observed output:

```text
pcap capture file, microsecond ts (little-endian)
version 2.4 (Ethernet, capture length 262144)
```

### Interpretation

- PCAP: Packet capture file format.
- Microsecond timestamps: Packet timestamps are stored with microsecond resolution.
- Little-endian: Byte ordering used in the capture file.
- Version 2.4: PCAP format version.
- Ethernet: Data-link type.
- Capture length 262144: Snapshot length recorded in the capture header.

This confirmed that the file was recognized as a PCAP capture.

## 13. Comparing tcpdump and TShark Behavior

I attempted to read the same file with tcpdump:

```bash
tcpdump -nn -r logs/day01-dns-capture.pcap
```

The command succeeded without sudo.

Relevant observed output:

```text
IP 10.0.2.15.59788 > 10.0.2.3.53:
53073+ A? example.com.

IP 10.0.2.3.53 > 10.0.2.15.59788:
53073 A 172.66.147.243, A 104.20.23.154

IP 10.0.2.15.41117 > 10.0.2.3.53:
3158+ AAAA? example.com.

IP 10.0.2.3.53 > 10.0.2.15.41117:
3158 0/0/1

IP 10.0.2.15.43056 > 10.0.2.3.53:
59699+ MX? example.com.

IP 10.0.2.3.53 > 10.0.2.15.43056:
59699 MX . 0
```

The output above is abbreviated for readability.

All six packets were successfully decoded.

This was an important diagnostic result because it demonstrated that the issue was specific to TShark or its execution environment rather than a general inability to access the file.

## 14. Verifying Evidence Integrity

Digital forensic evidence should be preserved and checked for unexpected modification.

A SHA-256 checksum provides a cryptographic fingerprint of a file.

To generate an initial checksum:

```bash
cd ~/Cybersecurity-Lab/01-Home-Lab/logs

sha256sum day01-dns-capture.pcap \
> day01-dns-capture.sha256
```

My recorded SHA-256 checksum was:

```text
bc6e2f53bcf27c079321ee611152a7b4a429b21458cd765786a7618a1be3338c
```

The checksum was verified using:

```bash
sha256sum -c day01-dns-capture.sha256
```

Actual result:

```text
day01-dns-capture.pcap: OK
```

Initially, I encountered another file-not-found error because the checksum file referenced the PCAP by its filename while I was executing verification from a different directory.

Changing to the logs directory resolved that problem.

A successful checksum comparison confirms that the current file matches the recorded hash.

It does not independently establish a complete chain of custody or prove who originally collected the evidence.

An existing evidence checksum should never be regenerated simply to make a failed verification pass.

## 15. Understanding Linux Access Control

Linux can enforce multiple layers of access restrictions.

### Discretionary Access Control (DAC)

DAC controls access through mechanisms such as:

- File ownership.
- User identity.
- Group membership.
- Read, write and execute permissions.
- Access control lists.

Common DAC-related commands include:

```bash
ls -l
chmod
chown
getfacl
```

### Mandatory Access Control (MAC)

MAC enforces additional security policies that can restrict the behavior of applications and processes.

AppArmor and SELinux are examples of Linux security mechanisms that implement mandatory access restrictions.

Traditional file permissions may allow access while an application security policy denies it.

```text
Application requests access
            |
            v
Linux filesystem permissions
            |
            v
Application security policy
            |
            v
Access granted only when
applicable checks succeed
```

This is a practical example of defense in depth.

## 16. Investigating TShark Installation

I verified the executable location:

```bash
command -v tshark
```

Observed output:

```text
/usr/bin/tshark
```

I checked the executable permissions:

```bash
ls -l "$(command -v tshark)"
```

I also inspected its installed package version:

```bash
apt policy tshark
```

Relevant observed output:

```text
Installed: 4.6.4-1
Candidate: 4.6.4-1
```

The application was installed through Ubuntu's package repositories.

There was no evidence at this stage that reinstalling TShark would address the observed access denial.

## 17. Investigating AppArmor

AppArmor is a Linux security framework that restricts applications according to defined profiles.

It can control operations including:

- File access.
- Program execution.
- Linux capabilities.
- Network-related permissions.
- Inter-process communication.

I checked the current AppArmor status:

```bash
sudo aa-status
```

Relevant output:

```text
apparmor module is loaded.

229 profiles are loaded.
151 profiles are in enforce mode.
3 profiles are in complain mode.
75 profiles are in unconfined mode.
```

The enforced profiles included:

```text
tshark
tshark//dumpcap
```

### AppArmor Modes

Enforce mode: Applies policy restrictions and blocks prohibited operations.

Complain mode: Generally logs violations of missing allow rules instead of enforcing them. Explicit deny rules can still be enforced.

Unconfined: The process is not subject to the corresponding restrictive profile in the same manner as an enforced profile.

The presence of an enforced TShark profile made AppArmor a relevant security mechanism to investigate.

## 18. Analyzing Kernel Audit Logs

I inspected recent kernel messages:

```bash
sudo journalctl -k --since "15 minutes ago" \
| grep -Ei 'apparmor|denied|tshark'
```

### Command Explanation

- journalctl: Queries the systemd journal.
- -k: Shows kernel messages.
- --since: Restricts the time range.
- grep: Searches text.
- -E: Enables extended regular expressions.
- -i: Performs case-insensitive matching.

The relevant audit entry contained:

```text
apparmor="DENIED"
operation="open"
class="file"
profile="tshark"
name="/home/kumar/Cybersecurity-Lab/01-Home-Lab/logs/day01-dns-capture.pcap"
requested_mask="r"
denied_mask="r"
fsuid=1000
ouid=1000
```

### Audit Log Interpretation

| Field | Meaning |
|---|---|
| apparmor="DENIED" | AppArmor rejected the requested operation |
| operation="open" | The application attempted to open a file |
| class="file" | The operation concerned filesystem access |
| profile="tshark" | The security profile responsible for the restriction |
| name | Path of the denied file |
| requested_mask="r" | Read access was requested |
| denied_mask="r" | Read access was denied |
| fsuid=1000 | Filesystem user identity |
| ouid=1000 | File owner's user ID |

Additional audit entries showed the same file being denied when TShark was executed with root privileges.

This provided direct evidence of the root cause.

## 19. Confirmed Root Cause

The AppArmor security profile applied to TShark denied read access to the laboratory PCAP file.

Traditional Linux file permissions were not the problem.

The investigation explained why:

- The file existed.
- The current user owned the file.
- Filesystem permissions allowed reading.
- tcpdump could decode the capture.
- TShark could not open it.
- Running TShark as root did not resolve the restriction.

Root privileges do not automatically exempt an application from mandatory security policies.

## 20. Inspecting the AppArmor Profile

I located the profile:

```bash
sudo find /etc/apparmor.d -iname '*tshark*'
```

Observed output:

```text
/etc/apparmor.d/tshark
```

I inspected relevant policy entries:

```bash
sudo grep -nE 'local/|pcap|HOME|include' \
/etc/apparmor.d/tshark
```

Relevant observed output:

```text
38: # Site-specific additions and overrides.
39: include if exists <local/tshark>

41: profile dumpcap {

64: file r /**.pcap{,ng}{,.gz},
65: owner rw /**.pcap{,ng}{,.gz},
```

The existing PCAP permissions at lines 64 and 65 appeared inside the dumpcap child profile.

A child profile's permissions do not automatically grant the same permissions to its parent profile.

The main profile supported a local configuration include:

```text
include if exists <local/tshark>
```

This provided a supported mechanism for adding site-specific permissions without directly modifying the original packaged policy.

## 21. Understanding Least Privilege

The principle of least privilege means granting only the access necessary for a required operation.

In this case, TShark only needed to read packet capture files belonging to my user inside a specific laboratory directory.

The following approaches would have introduced unnecessary security risks:

- Disabling AppArmor.
- Granting unrestricted filesystem access.
- Changing file permissions to 777.
- Running offline packet analysis as root unnecessarily.
- Placing the entire application profile into a less restrictive mode.

Instead, I selected a narrowly scoped, owner-restricted, read-only permission.

## 22. Implementing the Remediation

The following procedure can be reproduced on a compatible AppArmor configuration.

First, preserve the original profile for reference:

```bash
sudo cp /etc/apparmor.d/tshark \
"$HOME/Cybersecurity-Lab/01-Home-Lab/configs/tshark-original.apparmor"
```

Create the local configuration directory if necessary:

```bash
sudo mkdir -p /etc/apparmor.d/local
```

Open the local policy:

```bash
sudo nano /etc/apparmor.d/local/tshark
```

Preserve any existing local rules and add:

```text
# Allow TShark to read laboratory PCAP files
owner /home/kumar/Cybersecurity-Lab/01-Home-Lab/logs/*.pcap r,
```

Adapt the directory path to your own laboratory environment.

### Rule Explanation

| Component | Meaning |
|---|---|
| owner | Applies when the requesting filesystem user owns the file |
| /home/kumar/.../logs/ | Restricts access to a specific directory |
| *.pcap | Matches PCAP filenames in that directory |
| r | Grants read access |
| comma | Terminates the policy rule |

This is AppArmor policy syntax, not a Linux shell command.

The rule does not grant unrestricted filesystem access or additional write permissions.

## 23. Validating the Policy

Before loading the modified profile, I checked it using:

```bash
sudo apparmor_parser -Q -T /etc/apparmor.d/tshark
```

Arguments:

- -Q: Skip loading the policy into the kernel.
- -T: Skip reading the compiled policy cache.

The command completed without a visible error.

If validation produces an error, the configuration should be corrected before reloading the profile.

## 24. Reloading the AppArmor Profile

After validation, I executed:

```bash
sudo apparmor_parser -r -T /etc/apparmor.d/tshark
```

The -r argument replaces the currently loaded profile.

This reloads the affected application policy without requiring AppArmor to be disabled or Ubuntu to be restarted.

The command completed without a visible error.

## 25. Successful Post-Remediation Validation

I tested TShark again as my normal user:

```bash
tshark -r logs/day01-dns-capture.pcap
```

Actual observed result, abbreviated:

```text
1  0.000000  10.0.2.15 -> 10.0.2.3
   DNS Standard query 0xcf51 A example.com

2  0.049725  10.0.2.3 -> 10.0.2.15
   DNS Standard query response 0xcf51 A example.com
   A 172.66.147.243 A 104.20.23.154

3  0.056386  10.0.2.15 -> 10.0.2.3
   DNS Standard query 0x0c56 AAAA example.com

4  0.106686  10.0.2.3 -> 10.0.2.15
   DNS Standard query response 0x0c56 AAAA example.com

5  0.119216  10.0.2.15 -> 10.0.2.3
   DNS Standard query 0xe933 MX example.com

6  0.168628  10.0.2.3 -> 10.0.2.15
   DNS Standard query response 0xe933
   MX example.com MX 0 <Root>
```

All six DNS packets were successfully decoded without sudo.

The original permission-denied problem was resolved.

## 26. Verifying AppArmor Remained Active

I checked the security framework again:

```bash
sudo aa-status | grep -E 'enforce mode|complain mode|tshark'
```

Relevant observed output:

```text
151 profiles are in enforce mode.
   tshark
   tshark//dumpcap

3 profiles are in complain mode.
```

TShark and its dumpcap child profile remained in enforce mode.

This confirmed that application functionality was restored without disabling the security framework.

## 27. Saving Validation Evidence

I saved the successful TShark output:

```bash
tshark -r logs/day01-dns-capture.pcap \
2>&1 | tee logs/day01-tshark-validation.txt
```

The tee command displays the output and writes it to a file.

The 2>&1 syntax redirects standard error to standard output so both are included in the pipeline.

Additional recommended validation includes:

```bash
sudo journalctl -k --since "2 minutes ago" \
| grep -E 'DENIED.*profile="tshark"'
```

Only denials relevant to the authorized PCAP access should be investigated as part of this remediation.

Other AppArmor restrictions should remain in place unless a separate legitimate requirement is established.

## 28. DNS Packet Analysis

The original capture contained six DNS packets.

| Frame | Record | Transaction ID | Result |
|---|---|---|---|
| 1 | A query | 0xcf51 | IPv4 address requested |
| 2 | A response | 0xcf51 | Two IPv4 addresses |
| 3 | AAAA query | 0x0c56 | IPv6 address requested |
| 4 | AAAA response | 0x0c56 | No answer records |
| 5 | MX query | 0xe933 | Mail exchange requested |
| 6 | MX response | 0xe933 | Null MX record |

### DNS Transaction IDs

A transaction identifier helps associate a DNS response with its corresponding request.

The matching IDs in my capture were:

| Record type | Decimal ID | Hexadecimal ID |
|---|---:|---|
| A | 53073 | 0xcf51 |
| AAAA | 3158 | 0x0c56 |
| MX | 59699 | 0xe933 |

### DNS Client Ports

Each query used a temporary client-side UDP port:

| Query | Client port | DNS server port |
|---|---:|---:|
| A | 59788 | 53 |
| AAAA | 41117 | 53 |
| MX | 43056 | 53 |

Temporary client ports are commonly referred to as ephemeral ports.

## 29. Interpreting DNS Results

### A Record

The resolver returned:

```text
172.66.147.243
104.20.23.154
```

This demonstrated successful IPv4 address resolution for example.com during the capture.

### AAAA Record

The response contained zero answer records.

This was consistent with earlier IPv6-related observations in my laboratory.

However, this result alone does not establish why IPv6 records were unavailable.

The DNS response code and resolver behavior require further examination before determining the exact cause.

### MX Record

The response contained:

```text
MX 0 .
```

This is a Null MX record, indicating that the domain advertises that it does not accept email.

## 30. DNS Response Time Analysis

The observed response times were calculated by subtracting request timestamps from response timestamps.

| Record | Request time | Response time | Interval |
|---|---:|---:|---:|
| A | 0.000000 s | 0.049725 s | 49.725 ms |
| AAAA | 0.056386 s | 0.106686 s | 50.300 ms |
| MX | 0.119216 s | 0.168628 s | 49.412 ms |

Average response time:

```text
(49.725 + 50.300 + 49.412) / 3

49.812 ms
```

These are measurements from this specific guest-observed packet capture, not a general DNS performance benchmark.

## 31. Structured Analysis Using TShark

Once TShark was functioning correctly, structured protocol extraction became possible.

Example command:

```bash
tshark -r logs/day01-dns-capture.pcap \
-Y dns \
-T fields \
-e frame.number \
-e frame.time_relative \
-e ip.src \
-e ip.dst \
-e udp.srcport \
-e udp.dstport \
-e dns.id \
-e dns.qry.name \
-e dns.qry.type \
-e dns.flags.response \
-e dns.flags.rcode \
-e dns.count.answers \
-e dns.time \
-E header=y \
-E separator=, \
-E quote=d \
| tee logs/day01-dns-structured.csv
```

Important arguments:

- -r: Read an existing capture.
- -Y: Apply a display filter.
- -T fields: Extract selected protocol fields.
- -e: Specify an individual field.
- -E header=y: Include column headers.
- -E separator=,: Produce comma-separated output.
- -E quote=d: Use double quotes around values.

Structured extraction supports security automation, statistical analysis, SIEM ingestion and detection engineering.

## 32. Capture Filters vs Display Filters

| Capture filter | Display filter |
|---|---|
| Applied before packets are collected | Applied during packet analysis |
| Determines which packets are captured | Determines which captured packets are displayed |
| Uses BPF syntax | Uses Wireshark display filter syntax |
| Example: port 53 | Example: dns.flags.response == 1 |

Example: Display DNS requests only.

```bash
tshark -r logs/day01-dns-capture.pcap \
-Y 'dns.flags.response == 0'
```

Example: Display DNS responses only.

```bash
tshark -r logs/day01-dns-capture.pcap \
-Y 'dns.flags.response == 1'
```

Display filtering does not modify the original packet capture.

## 33. Troubleshooting Methodology

The investigation followed this sequence:

```text
Identify the application error
              |
Verify file existence
              |
Inspect user identity
              |
Check file ownership and permissions
              |
Inspect parent directory permissions
              |
Validate file format
              |
Compare application behavior
              |
Investigate AppArmor
              |
Analyze kernel audit logs
              |
Confirm root cause
              |
Implement least-privilege policy
              |
Validate and reload profile
              |
Test application functionality
              |
Verify security remains enabled
```

This methodology can be applied to many Linux application access problems.

## 34. Common Mistakes to Avoid

### Using chmod 777

This grants excessive filesystem permissions and does not necessarily resolve mandatory access restrictions.

### Assuming sudo solves every permission problem

Root processes can still be restricted by AppArmor profiles.

### Disabling AppArmor

This unnecessarily weakens the operating system's defense-in-depth configuration.

### Entering policy rules directly into the terminal

An AppArmor policy rule must be placed inside the appropriate configuration file.

Entering the owner rule as a shell command produces a command-not-found error.

### Ignoring relative paths

A correct filename can still produce a file-not-found error when the command is executed from the wrong directory.

### Forgetting to create evidence directories

Saving output using tee fails if the destination directory does not exist.

Create the required directory first:

```bash
mkdir -p tests
```

### Forgetting to reload the profile

Saving a security policy file does not automatically guarantee that the modified policy has been loaded into the kernel.

### Assuming every AppArmor denial must be removed

Only grant permissions necessary for the legitimate application operation.

Other security restrictions may be intentional.

## 35. Rollback Procedure

If the custom policy causes unexpected behavior, remove only the laboratory-specific rule while preserving unrelated existing rules.

```bash
sudo nano /etc/apparmor.d/local/tshark
```

Remove:

```text
owner /home/kumar/Cybersecurity-Lab/01-Home-Lab/logs/*.pcap r,
```

Validate the resulting policy:

```bash
sudo apparmor_parser -Q -T /etc/apparmor.d/tshark
```

If validation succeeds, reload it:

```bash
sudo apparmor_parser -r -T /etc/apparmor.d/tshark
```

This restores the earlier access restriction without disabling AppArmor globally.

## 36. Security and SOC Relevance

This investigation demonstrates concepts relevant to several areas of cybersecurity:

### SOC Operations

- Investigating application failures.
- Correlating application errors with kernel audit events.
- Analyzing DNS communication.
- Distinguishing legitimate security restrictions from potential security incidents.

### Linux Security Engineering

- Understanding DAC and MAC.
- Managing application confinement.
- Implementing least-privilege policies.
- Validating security configurations.

### Digital Forensics

- Collecting network evidence.
- Validating packet capture formats.
- Preserving original evidence.
- Verifying cryptographic checksums.

### Detection Engineering

- Extracting structured network fields.
- Identifying DNS transactions.
- Analyzing request-response behavior.
- Preparing network data for automated analysis.

## 37. Technical Interview Questions

**Why can an application receive permission denied when the file permissions are 644?**

Additional security mechanisms such as AppArmor can deny access independently of traditional filesystem permissions.

**What is the difference between DAC and MAC?**

DAC controls access using identities, ownership and permissions. MAC applies additional mandatory security policies.

**Why did sudo not solve the problem?**

The TShark process remained subject to its enforced AppArmor profile.

**What is AppArmor enforce mode?**

It applies security policy restrictions and blocks prohibited operations.

**What is the principle of least privilege?**

Grant only the permissions necessary to perform a required function.

**Why use a local AppArmor configuration?**

It separates site-specific customizations from the packaged security policy.

**What does apparmor_parser -r do?**

It replaces the currently loaded AppArmor profile.

**Why does directory execute permission matter?**

It allows a user to traverse the directory and access named files within it, subject to other access restrictions.

**What does SHA-256 verification establish?**

It establishes whether the current file matches a previously recorded cryptographic checksum.

**What is the difference between tcpdump and TShark?**

tcpdump provides lightweight packet capture and analysis. TShark provides extensive protocol decoding and structured field extraction.

**How would you investigate an application permission denial?**

I would verify the error, inspect identity and filesystem permissions, compare application behavior, investigate mandatory security policies, analyze audit logs and implement the smallest necessary remediation with validation.

## 38. Final Results

| Validation | Result |
|---|---|
| Packet capture created | Successful |
| PCAP file identified | Successful |
| DNS packets decoded using tcpdump | Six packets |
| Initial evidence checksum verification | Passed |
| AppArmor access denial | Confirmed |
| Root cause identified | Confirmed |
| Local AppArmor rule implemented | Successful |
| Profile validation | No visible errors |
| Profile reload | Successful |
| TShark without sudo | Successful |
| DNS packets decoded using TShark | Six packets |
| TShark enforce mode preserved | Confirmed |
| Successful validation log | Saved |

The original problem was successfully resolved using a narrowly scoped AppArmor permission.


              ## Validation and Testing

A formal security validation report was prepared to assess the effectiveness of the AppArmor remediation.

The validation includes application functionality, file ownership, kernel audit evidence, policy validation, least-privilege configuration, AppArmor enforcement and digital evidence integrity.

- [Remediation Validation Report](tests/remediation-validation.txt)
- [PCAP Integrity Verification](tests/pcap-integrity.txt)

**Functional remediation:** Verified.

**Full security regression validation:** Partially complete. Remaining tests include negative access testing, fresh post-remediation integrity verification, reboot persistence and rollback execution.

Additional recommended validation includes repeating the checksum comparison after remediation and checking policy persistence after a reboot. These additional results should be documented separately when verified.

## 39. Lessons Learned

This investigation helped me understand that Linux security operates through multiple layers.

A permission-denied error does not always mean file ownership or chmod permissions are incorrect.

Comparing application behavior and examining kernel audit logs allowed me to establish the actual cause rather than relying on assumptions.

The exercise also demonstrated the importance of:

- Evidence-based troubleshooting.
- Defense in depth.
- Application confinement.
- Least privilege.
- Digital evidence integrity.
- Network protocol analysis.
- Reproducible technical documentation.

Restoring functionality is important, but preserving the security posture of the system is equally important.

## 40. Security and Privacy Notice

All experiments were conducted inside my own authorized laboratory.

Raw packet captures may contain sensitive network information and should not be published without review.

Public repository evidence should be sanitized to avoid exposing credentials, authentication tokens, personal information, public IP addresses or unrelated system activity.

The original evidence should be retained separately.

## 41. References

- Ubuntu AppArmor documentation: https://documentation.ubuntu.com/server/how-to/security/apparmor/
- AppArmor: https://apparmor.net/
- TShark manual: https://www.wireshark.org/docs/man-pages/tshark.html
- Wireshark documentation: https://www.wireshark.org/docs/
- tcpdump: https://www.tcpdump.org/
- GNU Coreutils: https://www.gnu.org/software/coreutils/manual/

## 42. Related Project

Troubleshooting Ubuntu VM Internet Connectivity in UTM on macOS with an Active VPN:

https://github.com/sonalkr31/utm-macos-vpn-network-troubleshooting

## 43. Author

**Kumar Sonal**

Information Security Engineer | Master's Researcher in Critical Information Infrastructure Protection

Research and professional interests:

- Linux and Network Security
- SOC/SOAR and Detection Engineering
- Cloud Security
- AI/LLM Application Security
- Critical Information Infrastructure Protection

GitHub: https://github.com/sonalkr31

LinkedIn: https://www.linkedin.com/in/sonal-kumar-cyber/

## 44. License

Original project documentation may be distributed under the MIT License. Third-party software and configuration files remain subject to their respective licenses.

# 🖥️ IT Support Home Lab

<img width="800" alt="IT Support Home Lab banner" src="https://github.com/user-attachments/assets/4572df44-3ee7-4fcd-aee6-02d2bf0c2d69" />

A virtual lab where I practise everyday IT support work: setting up machines, managing user accounts, fixing software, diagnosing network faults and handling help desk tickets.

**Built by:** Richard Okon, First Class BSc Computing and Web Development

## At a glance

| Area | What I did | Tools |
|---|---|---|
| Virtual machines | Deployed Windows 11 Pro and Ubuntu 22.04 VMs | VMware Workstation Pro |
| User accounts | Created accounts, reset passwords, set group membership, practised lockout and unlock | Local Users and Groups (`lusrmgr.msc`) |
| Software | Installed, checked, repaired and removed applications | Programs and Features, application installers |
| Networking | Read IP settings, tested connectivity in stages, compared NAT and Bridged modes | `ipconfig`, `ping`, VMware network settings |
| Ticketing | Set up a help desk and worked five simulated tickets | Freshdesk |

**Jump to:** [Problems I solved](#problems-i-solved) · [Walkthrough](#walkthrough) · [What I learned](#what-i-learned) · [Next steps](#next-steps)

## Problems I solved

### 1. The VM had an IP address but no internet

- **Symptom:** In NAT mode, the Windows 11 VM had a valid IP address but couldn't reach external sites.
- **Checks:** `ipconfig` showed a valid address and pinging the default gateway worked, so the fault was beyond the local connection.
- **Fix:** I changed the VMware adapter from NAT to Bridged, so the VM got its address directly from my router.
- **Result:** `ping google.com` returned 4 of 4 packets with 0% loss.

### 2. An application stopped working

- **Symptom:** The 7-Zip desktop shortcut lost its icon as part of a simulated software fault.
- **Fix:** I ran the 7-Zip 26.00 installer again to restore the program files.
- **Result:** The installer completed successfully and 7-Zip was available again.

### 3. How much access should a help desk account have?

- **Task:** I added `helpdesk1` to the local Administrators group to see how group membership controls access.
- **Lesson:** Full admin rights are quick to grant but rarely the right choice. In a real workplace I would follow least privilege and give the account only the access it needs.

## Walkthrough

### Phase 1: Virtual machines

Windows 11 running in VMware Workstation Pro.

<img width="800" alt="Windows 11 desktop running in VMware Workstation" src="https://github.com/user-attachments/assets/6448c427-b397-4a69-a874-4c7c4633d22f" />

Programs and Features on the new VM, before I installed anything else. This was my software baseline.

<img width="800" alt="Programs and Features listing six programs on the new Windows 11 VM" src="https://github.com/user-attachments/assets/94347404-32b1-4edf-b549-e376c58624cf" />

### Phase 2: User accounts

The `helpdesk1` and `employee1` accounts in Local Users and Groups.

<img width="800" alt="Local Users and Groups showing the helpdesk1 and employee1 accounts" src="https://github.com/user-attachments/assets/9b6ddc78-f207-4c34-b033-adcc9e4be210" />

`helpdesk1` as a member of the Administrators and Users groups.

<img width="800" alt="helpdesk1 properties showing Administrators and Users group membership" src="https://github.com/user-attachments/assets/b36cee4e-08e6-444f-8a63-769249b7564c" />

### Phase 3: Software

Chrome, Notepad++ and 7-Zip opened after installation to confirm that each one worked.

<img width="800" alt="Chrome, Notepad++ and 7-Zip open in the Windows 11 VM" src="https://github.com/user-attachments/assets/be3a2eca-4ed9-4c64-b190-bbfe9ee4d267" />

**Fault:** the 7-Zip shortcut has lost its icon.

<img width="800" alt="Windows 11 desktop with a blank icon on the 7-Zip shortcut" src="https://github.com/user-attachments/assets/ac9038c6-b9e0-4c17-acf2-1d88442f2e10" />

**Fix:** the 7-Zip installer has finished.

<img width="800" alt="7-Zip setup window confirming that 7-Zip is installed" src="https://github.com/user-attachments/assets/613f1f0a-1e23-4810-9aeb-018a3bf6c994" />

### Phase 4: Networking

I tested in stages, from the VM outwards, to narrow down where a fault could be.

| Step | Command | What it checks |
|---|---|---|
| 1 | `ipconfig` | The VM has an IP address, subnet mask and gateway |
| 2 | `ping 127.0.0.1` | TCP/IP is working on the VM itself |
| 3 | `ping 192.168.1.254` | The VM can reach the router |
| 4 | `ping google.com` | DNS and the internet connection work |

Steps 1 and 2: IP settings and the loopback test. Public IPv6 addresses are redacted.

<img width="800" alt="ipconfig output and a successful ping to 127.0.0.1" src="https://github.com/user-attachments/assets/f631847f-3c60-40c0-b614-f279278fe215" />

Steps 3 and 4: the gateway and external tests, both with 0% packet loss.

<img width="800" alt="Successful pings to the default gateway and google.com" src="https://github.com/user-attachments/assets/689756c3-d853-4e8b-a48a-f30396e439f7" />

### Phase 5: Help desk tickets

I set up Freshdesk and logged five simulated tickets, prioritised by how badly each issue stopped the user from working.

| Ticket | User | Priority |
|---|---|---|
| Cannot log into computer | John Carter | High |
| No internet connection | Maria Lopez | High |
| Computer running very slow | Kevin Brown | Medium |
| Printer not printing | David Miller | Medium |
| Need Notepad++ installed | Sarah Kim | Low |

<img width="800" alt="Freshdesk queue showing five simulated support tickets" src="https://github.com/user-attachments/assets/28a58e46-525e-4d99-83f1-3b6df81d7859" />

The login ticket when it was first opened, assigned to me with High priority.

<img width="800" alt="Freshdesk ticket for a user who cannot log into their computer" src="https://github.com/user-attachments/assets/9144dfd0-2cbb-43fc-8bb8-1d6f9c616a91" />

*All users and companies in these tickets are fictional.*

## What I learned

- **Test in order.** Checking the machine, then the gateway, then the internet shows where a fault is without guessing.
- **Check the fix.** Opening an application or repeating a ping test proves that the problem is solved.
- **Give the least access needed.** Group membership is a security decision, not just a setup step.
- **Write it down.** Clear ticket notes help the next person to pick up the problem.

## Next steps

- [ ] Build a Windows Server domain controller and join the Windows 11 VM to Active Directory
- [ ] Apply Group Policy settings to domain users and computers
- [ ] Practise remote support with Remote Desktop
- [ ] Add SLA rules and canned responses in Freshdesk
- [ ] Practise user management and networking on the Ubuntu VM

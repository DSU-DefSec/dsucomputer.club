---
title: "Ethical Hacking Club"
---

# Ethical Hacking Club

## About Us

The Ethical Hacking Club is DSU's home for offensive security and red teaming. Our main focus is preparing for the Collegiate Penetration Testing Competition (CPTC), but you don't need to be on the CPTC team, or have any experience at all, to join us. If you're curious about how attackers think and want to learn by doing, you belong here.

At meetings we work through hands-on labs on platforms like Hack The Box and TryHackMe, talk through techniques and methodology, and help each other get unstuck. Beginners and experienced members work side by side.

## Leadership

**President:** Tenzing Gurung

## Meetings

We meet during regular Computer Club hours:

**Tuesdays and Thursdays, 6:00 to 7:00 PM CST**

Just show up. Bring a laptop if you have one.

## A Note on Ethics

Everything we teach is meant for systems you own or have explicit permission to test, such as lab platforms, competition environments, and your own virtual machines. Testing systems without authorization is illegal and against university policy. When in doubt, ask before you scan.

## Getting Started

You don't need any of this set up before your first meeting, but having it ready will let you jump straight into labs.

### 1. Create Your Accounts

Sign up for free accounts on both platforms:

- [Hack The Box](https://www.hackthebox.com/)
- [TryHackMe](https://tryhackme.com/)

Both offer in-browser attack machines, but connecting over VPN from your own machine gives you more control and fewer time limits.

### 2. Set Up a Hacking VM

We recommend running your tools inside a virtual machine rather than on your main operating system. A good starting setup is:

- **Hypervisor:** [VirtualBox](https://www.virtualbox.org/) or [VMware Workstation Pro](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion) (free for personal use). On Apple Silicon Macs, use VMware Fusion with an ARM64 image.
- **Operating system:** [Kali Linux](https://www.kali.org/get-kali/#kali-virtual-machines). The prebuilt VM images are the fastest way to get going.

### 3. Download Your VPN Configuration

Both platforms use OpenVPN to connect you to their lab networks.

- **TryHackMe:** Click your profile picture, open the **Access** page, and download a Machines VPN configuration.
- **Hack The Box:** Click **Connect to HTB** in the upper right of your dashboard and download a Machines VPN configuration.

### 4. Connect

**Windows**

Install [OpenVPN Connect](https://openvpn.net/client-connect-vpn-for-windows/). Open the app, click the **+** button, browse to the `.ovpn` file you downloaded, and import it. Toggle the profile on to connect.

**macOS**

Install [OpenVPN Connect](https://openvpn.net/client/) or [Tunnelblick](https://tunnelblick.net/), then import your `.ovpn` file the same way.

**Linux**

On Debian based systems (including Kali), install OpenVPN and start the connection:

```bash
sudo apt install openvpn
sudo openvpn --config /path/to/your-config.ovpn
```

The command will keep running and won't return you to a prompt. That's expected. Leave that terminal open while you work and press `Ctrl+C` when you want to disconnect.

### Tips

- **Run the VPN on your host instead of the VM.** If your VM's network adapter is set to NAT, it routes through your host machine, so connecting the VPN on the host lets both the host and the VM reach the lab.
- **Connect to one VPN at a time.** Running Hack The Box and TryHackMe VPNs simultaneously can cause routing conflicts.
- **Check your connection.** Once connected, run `ip a` (Linux) or `ipconfig` (Windows) and look for a `tun0` interface or a new adapter with a lab IP address.

## Where to Keep Learning

Meetings are a great start, but most of your growth will come from practicing on your own. Here are some resources we recommend, roughly grouped by where you are.

### Just Getting Started

- [TryHackMe](https://tryhackme.com/): Guided, beginner friendly rooms and learning paths. The Pre Security and Jr Penetration Tester paths are a great place to begin.
- [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/): A wargame that teaches Linux command line fundamentals one level at a time.
- [picoCTF](https://picoctf.org/): A free, beginner focused CTF platform from Carnegie Mellon with challenges available year round.

### Structured Courses

- [Hack The Box Academy](https://academy.hackthebox.com/): In depth modules covering everything from fundamentals to Active Directory attacks, with hands-on labs built in.
- [TCM Security Academy](https://academy.tcm-sec.com/): Practical penetration testing courses, several of which are free.
- [pwn.college](https://pwn.college/): Free courses from Arizona State University on Linux, assembly, binary exploitation, and more.

### Web Application Security

- [PortSwigger Web Security Academy](https://portswigger.net/web-security): Free, high quality labs covering nearly every major web vulnerability. A must for anyone interested in web hacking.
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/): A deliberately vulnerable web app you can run locally and attack.

### Practice Machines and Challenges

- [Hack The Box](https://www.hackthebox.com/): Realistic vulnerable machines and challenges, from easy to insane.
- [VulnHub](https://www.vulnhub.com/): Downloadable vulnerable VMs you can run in your own lab.
- [CTFtime](https://ctftime.org/): A calendar of upcoming CTF competitions you can join as a team.

### References to Keep Handy

- [HackTricks](https://book.hacktricks.wiki/): A huge collection of techniques and methodology for nearly every service and platform.
- [GTFOBins](https://gtfobins.github.io/) and [LOLBAS](https://lolbas-project.github.io/): How to abuse built-in Linux and Windows binaries for privilege escalation and more.
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings): Payloads and bypasses for common vulnerability classes.

## See You There

Questions before your first meeting? Find us at Computer Club or reach out to any club officer. We'll help you get set up.

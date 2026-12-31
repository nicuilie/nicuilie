<picture>
  <source media="(max-width: 600px)" srcset="./assets/network-mobile.svg">
  <img src="./assets/network.svg" width="100%" alt="Ilie Nicu-Fabian — IT support, networking and cybersecurity. A workstation connected through a switch to a server.">
</picture>

<p align="center">
  <a href="https://nicuilie.com/"><strong>nicuilie.com</strong></a> &nbsp; · &nbsp;
  <a href="https://nicuilie.com/#badges-title">Courses &amp; certifications</a>
</p>

I’m **Nicu**, an IT specialist and computer science student. I build Windows diagnostic tools, automate recurring support checks and track vulnerabilities being exploited in the wild.

My first question when something breaks is usually **“What changed since it last worked?”**

### What would you check first?

Two troubleshooting puzzles. Pick your next check, then open a case to compare it with mine.

<details>
<summary><strong>01 &nbsp; A gigabit connection tops out at 94 Mbps</strong></summary>

The same laptop gets 460 Mbps over Wi-Fi. On Ethernet, every speed test lands just under 100 Mbps.

I’d check the speed the network adapter negotiated with the switch.

```powershell
Get-NetAdapter | Select-Object Name, Status, LinkSpeed
```

If Ethernet shows **100 Mbps**, that explains the ceiling. I’d swap in a known-good cable and check the link speed again. If it’s still 100 Mbps, I’d try a different gigabit port. Changing one thing at a time tells me which change helped.

</details>

<details>
<summary><strong>02 &nbsp; A printer works for everyone except one laptop</strong></summary>

A colleague just printed a page. On my laptop, the job sits in the queue. Both computers show the same printer name.

I’d compare where the two queues send their jobs.

```powershell
Get-Printer | Select-Object Name, DriverName, PortName
```

Two queues can have the same display name and point to different destinations. For a direct TCP/IP printer, I’d compare the configured addresses. For a shared printer, I’d compare the server and share names. If they match, I’d check the local queue for paused or stalled jobs.

</details>

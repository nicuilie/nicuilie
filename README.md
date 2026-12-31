<picture>
  <source media="(max-width: 600px)" srcset="./assets/network-mobile.svg">
  <img src="./assets/network.svg" width="100%" alt="Ilie Nicu-Fabian — Cybersecurity, Digital Forensics and IT Support.">
</picture>

<p align="center">
  <a href="https://nicuilie.com/"><strong>nicuilie.com</strong></a> &nbsp; · &nbsp;
  <a href="https://nicuilie.com/#badges-title">Courses &amp; certifications</a>
</p>

I’m **Nicu**, a computer science student working in IT support. My main interests are **cybersecurity** and **digital forensics**. I like piecing together what happened on a Windows system from the traces it leaves behind.

I build diagnostic tools for Windows and automate routine checks. On the security side, I follow vulnerabilities being exploited in the wild and use open sources to put threat reports in context.

### What can the evidence tell us?

<details>
<summary><strong>01 &nbsp; Digital forensics</strong> &nbsp;·&nbsp; Was the file ever opened?</summary>

A browser records a download at 09:14. The user remembers seeing the file but can’t recall opening it.

I’d start a timeline with the download, then look for a matching entry in the application’s recent files and a Windows shortcut pointing to the same path. I’d check the time zone on each source before comparing timestamps.

A download record alone tells me very little about what happened next. Even evidence that an application opened the file leaves a separate question about who initiated it.

</details>

<details>
<summary><strong>02 &nbsp; Cybersecurity</strong> &nbsp;·&nbsp; Two sign-ins, two countries, ten minutes apart</summary>

I’d compare device IDs, authentication methods and session history, then check which networks the sign-ins came from. A VPN or a mobile network can change where an IP address appears to be located.

The detail I’d look for next is what the account did after the second sign-in. A new forwarding rule or an unexpected change to recovery settings would give me a concrete event to investigate.

</details>

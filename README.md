<picture>
  <source media="(max-width: 600px)" srcset="./assets/profile-mobile-d2fea26f.svg">
  <img src="./assets/profile-desktop-c985fe71.svg" width="100%" alt="Ilie Nicu-Fabian — Cybersecurity, AI &amp; Automation and IT Support.">
</picture>

<p align="center">
  <a href="https://nicuilie.com/"><strong>nicuilie.com</strong></a> &nbsp; · &nbsp;
  <a href="https://nicuilie.com/#badges-title">Courses &amp; certifications</a>
</p>

I’m **Nicu**, a computer science student working in **IT support**. I build Windows diagnostic tools and automate recurring support checks.

My main interest is **cybersecurity**. I follow actively exploited vulnerabilities and use open sources to put threat reports in context. I’m also exploring how **AI** can help sort through alerts while keeping the original evidence easy to check.

### Three cases to explore

<details>
<summary><strong>01 &nbsp; AI &amp; automation</strong> &nbsp;·&nbsp; Five alerts, one vulnerability?</summary>

Five advisories land in the inbox. Three mention the same CVE, but each covers a different product version.

I’d use **n8n** to group the advisories by CVE and keep the affected versions and source links together. Then I’d ask an AI model to summarize what changed between them.

Before acting, I’d compare the summary with the vendor’s advisory and the installed version. If the sources disagree, the workflow should flag the discrepancy for review.

</details>

<details>
<summary><strong>02 &nbsp; Cybersecurity</strong> &nbsp;·&nbsp; Two sign-ins, two countries, ten minutes apart</summary>

I’d compare device IDs, authentication methods and session history, then check which networks the sign-ins came from. A VPN or a mobile network can change where an IP address appears to be located.

The detail I’d look for next is what the account did after the second sign-in. A new forwarding rule or an unexpected change to recovery settings would give me a concrete event to investigate.

</details>

<details>
<summary><strong>03 &nbsp; Windows artifacts</strong> &nbsp;·&nbsp; Was the file ever opened?</summary>

A browser records a download at 09:14. The user remembers seeing the file but can’t recall opening it.

One habit I’ve picked up from studying digital forensics is to build a timeline. I’d start with the download, then look for an entry in the application’s recent files or a Windows shortcut pointing to the same path. I’d check the time zone on each source before comparing timestamps.

A download record alone tells me very little about what happened next. Even evidence that an application opened the file leaves a separate question about who initiated it.

</details>

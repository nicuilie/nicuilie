<picture>
  <source media="(max-width: 600px)" srcset="./assets/profile-mobile-d2fea26f.svg">
  <img src="./assets/profile-desktop-c985fe71.svg" width="100%" alt="Ilie Nicu-Fabian — Cybersecurity, AI &amp; Automation and IT Support.">
</picture>

<p align="center">
  <a href="https://nicuilie.com/"><img src="./assets/website-nicuilie.svg" width="218" height="28" alt="Website: nicuilie.com"></a><br>
  <a href="https://nicuilie.com/#badges-title">Courses &amp; certifications</a>
</p>

I’m **Nicu**. I work in IT support and study computer science. Give me a task that involves copying information between three apps every morning and I’ll probably spend the afternoon automating it.

I use **AI and automation** to connect apps, pull key details from documents and turn scattered updates into reports. I’m also drawn to the investigative side of **cybersecurity**, especially OSINT and threat intelligence.

### Open source

**[Cowrie](https://github.com/cowrie/cowrie) · SSH and Telnet honeypot** &nbsp; · &nbsp; [PR #40971 · Merged](https://github.com/cowrie/cowrie/pull/40971)

In Cowrie’s emulated shell, `which readlink` found the command, but running it returned “No such file or directory.” I implemented `readlink` in Python and added tests for symbolic links, missing paths and loops. Scripts can now use `readlink -f` to resolve paths inside the honeypot.

### Three cases to explore

<details>
<summary><strong>01 &nbsp; AI &amp; automation</strong> &nbsp;·&nbsp; Can a weekly report write itself?</summary>

Project updates arrive in emails, meeting notes and a shared spreadsheet. Every Friday, someone has to work out what changed, what’s blocked and who’s doing what next.

I’d schedule the workflow in **n8n** and use **PowerShell** to collect the latest exports from a shared Windows folder. A **Python** script would match updates to project IDs, remove duplicates and flag conflicting dates. An **AI** model could then draft a short summary for each project with links to the original notes.

If a meeting note says “done” but the spreadsheet still says “in progress,” I’d flag the mismatch for review. That’s the part I’d want a person to spend time on.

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

# Kaan Uysal

**Computer Science Student | IT Support & Systems | AI Applications**

I'm a Computer Science student at VIZJA University in Warsaw, specialising in Artificial Intelligence and Data Science. I build practical projects around Windows endpoint diagnostics, IT support workflows, application development and AI-assisted troubleshooting. I'm interested in internships and junior opportunities in IT Support, IT Systems, Application Support and AI-enabled technical support.

## Technical Skills

- **Windows & IT Support:** Windows 10/11, processes, services, Task Manager, Event Viewer, local accounts, local groups, NTFS permissions, troubleshooting
- **Networking:** IPv4, DHCP, DNS, default gateway, ICMP/ping, TCP connectivity and port checks, HTTP/HTTPS fundamentals
- **Scripting & Programming:** PowerShell (diagnostic scripting), Python (basic), Java (intermediate), HTML/CSS (basic)
- **Backend & Data:** Flask, REST APIs, JSON, SQL, SQLite
- **AI Application Concepts:** Rule-based ticket classification, keyword-based knowledge retrieval, optional LLM-compatible API integration with explicit opt-in
- **Tools:** Git/GitHub, VS Code, IntelliJ IDEA
- **Currently developing:** SupportOps; learning Docker, automated testing, ML/LLM application patterns and web application security

## Featured Projects

### SupportOps — IT Operations & AI-Assisted Support Platform
**WORKING LOCAL PROTOTYPE | Python, Flask, SQLite, PowerShell**

Built and locally ran a full-stack IT operations prototype that brings endpoint auditing, service desk workflows, reporting and AI-assisted ticket analysis into one application.

**Implemented features**
- Flask dashboard with ticket totals, status and priority metrics, recent tickets and workload breakdown.
- Ticket workflow with create, search, filter, status/priority updates, comments and deletion confirmation; SQLite persistence.
- Read-only PowerShell endpoint/access audit collecting Windows and device details, local users, local Administrators membership and folder ACL permissions.
- Timestamped JSON audit reports, audit history, report detail views and Flask API endpoints.
- Local ticket analysis baseline that suggests category, priority, summary, diagnostic steps and a user reply.
- Local knowledge-base retrieval using ticket keywords and matching support articles.

**AI configuration and limitations**
- The default analysis is a transparent rules-based baseline with keyword retrieval; it is not a trained machine-learning model or embedding-based RAG system.
- An optional OpenAI-compatible chat-completions provider can be configured. External ticket-text transfer is disabled by default and requires explicit opt-in; basic redaction and human review are included.
- The prototype is intended for local learning and demonstration, not production deployment. Authentication/RBAC and production hardening remain future work.

### [Windows IT Support Diagnostics Toolkit](https://github.com/Kaan79/windows-it-support-diagnostics)
A read-only PowerShell toolkit for collecting Windows and network diagnostics.
- Collects operating system, uptime, active network adapter, IPv4, gateway and DNS details.
- Tests gateway/public IP reachability, DNS resolution and TCP connectivity to port 443.
- Checks selected Windows services and recent Service Control Manager events.
- Generates timestamped text reports.

### [Java Client-Server Chat Application](https://github.com/Kaan79/java-client-server-chat)
A Java console chat application using TCP sockets and multithreading.
- Supports multiple client connections with separate client-handler threads.
- Includes nickname-based messaging and a `/quit` command.

### Blog Web Application — Team Academic Project
Contributed to a SQLite-backed blog platform with user and administrator panels, post submission and article-view tracking.

## Education

**VIZJA University — Warsaw, Poland**  
Computer Science — Artificial Intelligence and Data Science  
October 2024 – Present

**Karabük University — Türkiye**  
Associate Degree in Civil Defense and Firefighting  
September 2022 – June 2024

## Languages & Additional

- Turkish — Native
- English — C1
- Polish — A1 (currently learning)
- Training: First Aid, KBRN, Search & Rescue, rope techniques
- Driving licences: B, A2

## Contact

- Warsaw, Poland
- Email: [uysalkaan51@gmail.com](mailto:uysalkaan51@gmail.com)
- GitHub: [github.com/Kaan79](https://github.com/Kaan79)

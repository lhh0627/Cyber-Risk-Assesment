<img width="3504" height="2546" alt="Hilti system and data flow" src="https://github.com/user-attachments/assets/fea986b2-8dea-48fc-a404-a4f4166435fc" /># Hilti system and data flow

A study of how Hilti's main IT systems most likely work together, and what data moves between them.

> [!IMPORTANT]
> **For research and study only.** I made this personal project to learn about IT and cyber risk.
>
> - It is unofficial. Hilti did not make, check or approve it.
> - It uses public sources only, as of 31 December 2026. No Hilti system was accessed or tested.
> - Some links are my own inference and may be wrong. Please do not treat this as a description of Hilti's actual systems or security.
> - Product names and trademarks belong to their owners.

![Hilti system and data flow]<img width="3504" height="2546" alt="Hilti system and data flow" src="https://github.com/user-attachments/assets/5ec155a2-9eda-4848-bc2e-0b9f024c3acf" />


## The short version

Hilti makes tools, software and services for the construction industry. Its IT has four main parts:

1. **Business systems.** SAP handles orders, stock and finance. Salesforce holds customer records. Workday holds employee records.
2. **Middleware.** This software sits between the business systems and passes data from one to another.
3. **Customer products.** ON!Track helps customers find and manage their tools. It runs on Amazon Web Services (AWS).
4. **Shared services.** These cover staff login, software delivery, security monitoring and the company network.

SAP runs on Microsoft Azure, while ON!Track runs on AWS. So Hilti uses at least two large cloud providers.

## How to read the picture

| Mark | Meaning |
|---|---|
| Box | A system, a group of people or a team |
| Numbered arrow | Data moving from one box to another |
| Solid arrow | Public sources support the link |
| Dashed arrow | Inferred: the systems are known, but the link is my reading |
| Blue | Customers, orders and money |
| Purple | People and logins |
| Green | Tool and app data |
| Orange | Code and changes |
| Red | Security |

In the workflow diagrams below, dotted arrows also mean inferred.

## The systems

| System | What it does |
|---|---|
| **SAP S/4HANA** | The core business system for orders, stock and finance |
| **SAP Subscription Billing** | Charges customers for software subscriptions |
| **SAP Event Mesh** | Carries messages between SAP services |
| **SAP BW** | Stores business figures for reporting |
| **Salesforce** | Holds customer contacts, visits and sales territories |
| **Workday** | The global HR system |
| **Hilti Online** | The web shop and shopping app |
| **Middleware** | Connects SAP, Salesforce, Workday and other systems |
| **Data lake** | Collects data from many systems for analysis |
| **ON!Track** | Shows customers which tools they own, where they are and who has them |
| **Charger module** | Reads a Nuron battery and sends its data over the mobile network |
| **Hilti IoT Cloud** | Receives the tool data |
| **Akamai** | Filters web traffic before it reaches ON!Track |
| **Axway API gateway** | Checks each ON!Track request and sends it to the right place |
| **Aurora database** | Stores live ON!Track data |
| **Microsoft Entra ID** | Checks staff logins and decides what each person can open |
| **Jira, Confluence and Miro** | Tickets, documents and shared whiteboards |
| **GitLab** | Stores code, and tests and delivers changes |
| **Terraform** | Creates cloud servers and settings from code |
| **SIEM, SOAR and XDR** | Security tools that collect logs, automate responses and detect attacks |

## Workflows

### 1. Staff sign-in

**Starts when** a staff member opens a work system. **Ends when** they get the access their job allows.

```mermaid
flowchart LR
    A[Hilti staff] -->|1. Password and second check| B[Entra ID]
    B -->|2. Access role| C[AWS systems]
    B -.->|3. Same login| D[Salesforce and Workday]
```

1. The staff member enters a user name and password.
2. Entra ID asks for a second check. Remote access to live ON!Track systems needs a hardware token, a small physical device.
3. Entra ID looks up the person's groups. The groups decide what they can do in AWS.
4. The same login probably opens the other business systems too.

**Confirmed:** the Entra ID and AWS steps, for ON!Track. **Inferred:** the same login for Salesforce and Workday.

### 2. Sale to invoice

**Starts when** a customer wants to buy. **Ends when** the order is delivered and billed.

```mermaid
flowchart LR
    S[Salesperson] -->|4. Visits and quotes| SF[Salesforce]
    C[Customer] -->|9. Order| W[Hilti Online]
    SF <-->|6. Customers and orders| M[Middleware]
    W -.->|10. Web orders| M
    M <-->|8. Orders, stock and status| SAP[SAP S/4HANA]
    SAP -.->|13. Business figures| BW[SAP BW]
```

1. The order starts through a salesperson or in the online shop.
2. The middleware passes it to SAP.
3. SAP checks the stock, records the order, starts the delivery and creates the invoice.
4. The order status travels back, so sales staff can see it.
5. The sales figures are copied to SAP BW for reports.

**Confirmed:** the middleware connects SAP and Salesforce. **Inferred:** the order of the steps, the web shop link and the SAP BW link.

### 3. Software subscription

**Starts when** a customer subscribes to Hilti software, such as PROFIS Engineering or Fieldwire. **Ends when** the revenue is recorded.

```mermaid
flowchart LR
    C[Customer] -->|9. Order| W[Hilti Online]
    W -.->|11. Subscription| B[SAP Subscription Billing]
    B -->|12. Charges and revenue| S[SAP S/4HANA]
```

1. The customer chooses a subscription.
2. SAP Subscription Billing records the plan and works out each charge.
3. SAP Event Mesh carries messages about changes between the SAP services.
4. SAP S/4HANA records the revenue.

**Confirmed:** the SAP billing service, Event Mesh and the link to S/4HANA. **Inferred:** that the subscription starts in Hilti Online.

### 4. Joiner to leaver

**Starts when** someone is hired. **Ends when** they leave and lose access.

```mermaid
flowchart LR
    HR[HR staff] -->|5. New staff and changes| W[Workday]
    W <-->|7. Staff changes| M[Middleware]
    M -.->|Creates or removes login| E[Entra ID]
    E -->|2. Access role| S[AWS systems]
```

1. HR adds the new employee to Workday.
2. The middleware passes staff details to other systems that need them.
3. A login is created, and groups are set to match the job.
4. If the person changes role, their access should change too.
5. When the person leaves, their login should be removed.

**Confirmed:** Workday is the global HR system and is connected to the middleware. **Inferred:** that Workday triggers the creation and removal of logins. That arrow has no number because it is not in the main picture.

### 5. Tool on a building site

**Starts when** a worker charges a Nuron battery. **Ends when** the customer sees the tool data in ON!Track.

```mermaid
flowchart LR
    T[Nuron tool battery] -->|20. Tool and battery data| C[Charger module]
    C -->|21. Mobile network| I[Hilti IoT Cloud]
    I -->|22. Health and last place| O[ON!Track]
    O -->|18. Save| D[Aurora database]
```

1. The battery stores information about itself and the tool.
2. The worker puts it on a charger that has a data module.
3. The module sends the data using its own built-in SIM, so the site needs no Wi-Fi.
4. If the signal is weak, it saves data from up to 50 batteries and tries again later.
5. The Hilti IoT Cloud receives the data and passes it to Hilti's data services.
6. The customer can see details such as battery health and last charging place.

**Confirmed:** the path from battery to IoT Cloud to data services.

### 6. Customer uses ON!Track

**Starts when** a customer opens the app. **Ends when** the data is shown or saved.

```mermaid
flowchart TD
    C[Customer] -->|15. App use| A[Akamai web filter]
    A -->|16. Clean requests| G[Axway API gateway]
    G -->|17. Approved requests| O[ON!Track on AWS]
    O -->|18. Tools, sites and users| D[Aurora database]
    D -->|19. Daily encrypted copy| B[Backup in another AWS region]
```

1. The customer opens the app or website.
2. Akamai blocks bots and common web attacks.
3. The gateway checks the token, a digital pass that proves the customer has logged in.
4. ON!Track handles the request.
5. The data is read from or saved to the Aurora database.
6. A daily encrypted backup goes to a separate AWS region and is kept for 14 days.

**Confirmed:** all steps, as described in the ON!Track security report for December 2024 to February 2025.

### 7. Code to live

**Starts when** a team plans a change. **Ends when** the change is running.

```mermaid
flowchart LR
    D[Developer] -->|24. Tasks and notes| J[Jira and Confluence]
    J -.->|25. Code change| G[GitLab]
    G -->|26. Tested code| T[Terraform]
    T -->|27. Setup and new version| A[AWS]
```

1. The team writes the task in Jira and keeps notes in Confluence.
2. A developer writes the code and saves it in GitLab.
3. Another person reviews the code. This is required for ON!Track.
4. GitLab runs automated tests.
5. Terraform creates or changes the cloud servers.
6. The new version goes live, and monitoring tools watch for errors.

**Confirmed:** GitLab, Terraform and AWS for a marketing data platform, and Jira and Confluence for digital product teams. **Inferred:** that all teams use the same path, and the link from Jira to GitLab.

### 8. Data to reports

**Starts when** business systems create data. **Ends when** a team uses it to make a decision.

```mermaid
flowchart LR
    M[Middleware] -.->|14. Sales data| L[Data lake]
    I[Hilti IoT Cloud] -.->|23. Tool data| L
    S[SAP S/4HANA] -.->|13. Business figures| B[SAP BW]
    L --> R[Reports and analysis]
    B --> R
```

1. Sales and tool data are copied into the data lake.
2. The data is cleaned and put into a common format.
3. Finance, stock and sales figures go to SAP BW.
4. Teams use both to build reports and study trends.

**Confirmed:** the data lake handles sales and IoT data, and Hilti uses SAP BW. **Inferred:** the exact route into each one.

### 9. Security alert

**Starts when** a system records something unusual. **Ends when** the threat is stopped.

```mermaid
flowchart LR
    A[AWS systems] -.->|28. Activity logs| M[Monitoring tools]
    M -->|29. Alert| I[Incident response]
    I -.->|30. Block login| E[Entra ID]
```

1. Systems record who did what, and when. These records are called logs.
2. Monitoring tools collect the logs and look for unusual behaviour.
3. The tools raise an alert, and the incident response team investigates.
4. If a login was stolen, the team blocks it, then fixes the cause.

**Confirmed:** Hilti has these types of tool and an incident response team. **Inferred:** where the logs come from and how a login is blocked.

## Where it runs

| What | Where |
|---|---|
| Main IT hubs | Buchs (Switzerland), Petaling Jaya (Malaysia), Plano and Tulsa (USA) |
| SAP S/4HANA | Microsoft Azure. The region is not public |
| ON!Track | AWS in Ireland and Frankfurt |
| Middleware, IoT Cloud and data lake | Shown on AWS in the picture, but this is inferred |
| Hilti Online | Not public |

## Method and limits

I read Hilti job adverts, product help pages, a security report and supplier case studies. I marked a link as confirmed only when a source supported it, and filled the gaps with common industry practice.

- The real design is more complex, and some details may have changed.
- Job adverts show what a team uses, not what the whole company uses.
- Several details come from one product, ON!Track, and may not apply to other systems.

Found a mistake? Please open an issue with a link to a public source. Please do not share confidential information.

## Sources

- [ON!Track SOC 3 security report](https://assets.hilti.com/api/public/content/5001346-original?v=3c7aca2c)
- [Where Hilti hosts ON!Track](https://help.ontrack3.hilti.com/hc/en-us/articles/37692632869777-Where-does-Hilti-host-the-IT-infrastructure-for-its-services-and-who-owns-the-data-centers)
- [How charger data is shared](https://help.ontrack3.hilti.com/hc/en-us/articles/38723151355025-Cordless-Data-Module-CDM-charging-cycle-and-data-sharing)
- [Microsoft: Hilti and SAP on Azure](https://microsoft.com/en/customers/story/1615496342320106124-hilti-manufacturing-azure)
- [Diginomica: Hilti CIO on SAP](https://diginomica.com/cloud-resilience-scale-and-clean-core-hilti-shares-results-sap-btp-and-rise)
- [Workday: Hilti customer story](https://www.workday.com/en-us/customer-stories/a-h/hilti-one-global-system-for-all.html)
- [Hilti job: Cloud Solution Architect](https://careers.hilti.group/da/jobs/18076-en/cloud-solution-architect/)
- [Hilti job: Salesforce business analyst](https://careers.hilti.group/en/jobs/18121-en/it-business-analyst-salesforce/)
- [Hilti job: DataOps and DevOps](https://careers.hilti.group/en/jobs/12768-en/dataops-devops-hilti-marketing-data-platform)
- [Hilti job: Data engineer intern](https://careers.hilti.group/en/jobs/43666-en/data-engineer-intern/)
- [Hilti job: Business intelligence analyst](https://careers.hilti.group/en/jobs/18210-en/business-intelligence-analyst/)
- [Hilti job: E-commerce product owner](https://careers.hilti.group/en/jobs/wd-0040271-en/product-owner-e-commerce/)
- [Hilti job: Mobile app product owner](https://careers.hilti.group/en/jobs/21857-en/product-owner-hilti-mobile-app/)
- [Hilti job: Platform technical product owner](https://careers.hilti.group/en-us/jobs/21098-en/senior-platform-technical-product-owner/)
- [Hilti job: IT infrastructure engineer](https://careers.hilti.group/nl/jobs/wd-0030457-en/it-infrastructure-engineer)
- [Hilti job: Cybersecurity internship, Malaysia](https://careers.hilti.group/en/jobs/14899-en/internship-cybersecurity/)
- [Hilti job: Cybersecurity internship, Buchs](https://careers.hilti.group/en/jobs/19799-en/intern-cybersecurity-m-f-x/)

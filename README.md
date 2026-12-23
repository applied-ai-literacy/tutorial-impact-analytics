# Impact Analytics Dashboards  

![Version: v1.0](https://img.shields.io/badge/version-v1.0-blue.svg)
![Status: Published](https://img.shields.io/badge/status-published-brightgreen.svg)

*Accessibility verified: screen-reader friendly, plain-language compliant*

Built as part of the [Applied AI Innovation and Research Enablement (AIRE) program](https://github.com/aire-program).

Measuring learning impact is about more than numbers—it’s about understanding how programs reach, include, and support diverse learners.  
This tutorial introduces how to design **impact analytics dashboards** using **Power BI**, **Microsoft Fabric**, and **Excel Copilot**. You’ll learn to visualize reach, inclusion, and engagement data through accessible visual storytelling and transparent metrics.  
By the end, you’ll have a fully functional, ethical, and reproducible dashboard that communicates learning impact clearly to educators, administrators, and community stakeholders.

## What You’ll Learn
- Collect, prepare, and visualize learning analytics data in **Power BI** and **Fabric**.  
- Apply inclusive visualization practices that reflect diversity and accessibility.  
- Communicate impact and transparency through data storytelling.  
- Reflect on equity and data ethics in [`/deliverables/REFLECTION.md`](deliverables/REFLECTION.md).  

## Tools You’ll Use
- **Power BI** – to build interactive, accessible dashboards.  
- **Microsoft Fabric** – to integrate, query, and share data pipelines.  
- **Excel Copilot** – to organize and pre-clean data for analysis and visualization.  

## Prerequisites
- A work or school Microsoft account with access to **Power BI** and **Fabric**. You can use the [60-day free Fabric trial](https://learn.microsoft.com/en-us/fabric/fundamentals/fabric-trial).  
- **If you don’t see Copilot in Excel:** it depends on your Microsoft 365 license. You can paste your text or table into [Copilot Chat](https://copilot.cloud.microsoft) and use the same prompts.  
- Basic familiarity with Excel data management.  
- A sample dataset representing learners, sessions, or outcomes (e.g., participant demographics, completion rates).  

## Hands-On Build

### Step 1 – Prepare Data in Excel  
**What:** Open your dataset in **Excel Copilot** and ask:  
> “Summarize learner demographics and participation trends for dashboard use.”  
**Why:** This prepares structured and summarized data for import into Power BI.  
**Validate:** Each column is labeled clearly (e.g., `Region`, `AgeGroup`, `CompletionRate`) and contains clean, non-empty values.

### Step 2 – Import Data into Fabric  
**What:** Save the cleaned Excel file as a CSV. In Fabric, create a **Lakehouse** and upload the CSV to its **Files** folder. Open the menu next to the file and choose **Load to Tables**.  
**Why:** Centralizing data in Fabric ensures reproducibility and shared access across teams.  
**Validate:** The dataset appears under *Tables* with correct field types.

### Step 3 – Connect Power BI to Fabric  
**What:** In Power BI, select **Get Data**, search for **Lakehouse**, and connect to your table.  
**Why:** This integrates your data pipeline for dynamic updates and centralized control.  
**Validate:** The dataset loads successfully with all fields visible in the *Fields* pane.

### Step 4 – Create Key Visuals  
**What:** Add visuals that represent reach, inclusion, and impact—such as bar charts (participation by region), pie charts (demographic diversity), and line charts (completion over time).  
**Why:** Visual variety supports comprehensive storytelling across different impact dimensions.  
**Validate:** Each visual accurately represents underlying data and updates dynamically when filters are applied.

### Step 5 – Add Accessibility and Descriptive Labels  
**What:** Edit titles, axis labels, and tooltips to use plain language.  
**Why:** Accessible dashboards ensure all viewers, including those using assistive technology, can interpret insights.  
**Validate:** Screen-reader preview mode confirms that all elements are labeled meaningfully.

### Step 6 – Incorporate Inclusion Metrics  
**What:** Add a calculated field in Power BI to show inclusion ratios (e.g., participation by gender or region).  
**Why:** Including equity metrics contextualizes impact across learner populations.  
**Validate:** The calculated field returns accurate values that reflect proportional representation.

### Step 7 – Build a Summary Dashboard  
**What:** Combine visuals into a single report page that highlights key metrics, trends, and inclusion insights.  
**Why:** A unified dashboard communicates impact and transparency to stakeholders.  
**Validate:** The dashboard layout is clean, balanced, and accessible on both desktop and mobile views.

### Step 8 – Publish or Share Securely  
**What:** Publish the dashboard to **Power BI Service** or **Fabric Workspace** with access permissions set to “View Only.”  
**Why:** Controlled sharing ensures confidentiality and data integrity while allowing open engagement.  
**Validate:** Authorized users can access the dashboard, and sensitive data remains protected.

### Step 9 – Reflect on Impact and Inclusion  
**What:** In `/deliverables/REFLECTION.md`, summarize what your dashboard reveals about reach, engagement, and inclusion.  
**Why:** Reflection transforms raw metrics into actionable understanding for continuous improvement.  
**Validate:** Reflection includes at least one example of how visualization informed design or policy changes.

## Responsible AI Checklist
| Principle | Analytics Question |
|------------|--------------------|
| **Bias** | Does your data overrepresent or exclude specific groups? |
| **Consent** | Were learners informed about how their data would be used for analytics? |
| **Provenance** | Are data sources and transformations clearly documented? |
| **Accessibility** | Can all users access and understand dashboard visuals? |
| **Contextual Risk** | Could visualized data be misinterpreted or used without proper context? |

## Validate & Troubleshoot
- **Data not refreshing?** Ensure dataset refresh is scheduled and Fabric connection remains active.  
- **Visual overlap?** Use *View → Gridlines* in Power BI to align components precisely.  
- **Accessibility warnings?** Review using Microsoft’s Accessibility Checker under *View → Performance Analyzer*.  
- **Inclusion ratio errors?** Check formula logic and confirm consistent categorical values.  

## Deliverable Checklist
- [ ] Dataset prepared and uploaded to Fabric.  
- [ ] Dashboard created in Power BI.  
- [ ] Accessibility and inclusion metrics applied.  
- [ ] Reflection documented in `/deliverables/REFLECTION.md`.  

© 2025 Ethan Watrall. Licensed under the MIT License.

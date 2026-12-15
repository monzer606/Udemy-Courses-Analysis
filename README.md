# Udemy Courses Analytics — Power BI Dashboard
<img width="640" height="361" alt="4" src="https://github.com/user-attachments/assets/04167dcd-2497-4b15-8e42-f3e74673a861" />

[Placeholder: Badges for Power BI Compatibility, Report Format (PBIR), and Repository License]

**Turn raw Udemy course catalog data into clear pricing, enrollment, and curriculum decisions.** This interactive 4-page Power BI report tracks subscriber volume, estimated revenue, and content engagement across subjects and difficulty levels so stakeholders can spot high-demand niches in seconds.

![Dashboard Preview](./assets/dashboard-overview.png)
[Placeholder: Add an interactive GIF walkthrough showing cross-filtering across pages and drill-through navigation]

---

## Why Use This Report?

* **Instant Executive Snapshot:** Track total courses, subscriber growth, and estimated gross revenue from a single top-level overview.
* **Actionable Pricing & Content Benchmarks:** Compare paid vs. free performance, price tiers, lecture counts, and course duration against actual subscriber conversion.
* **Modern PBIR Architecture:** Built using Power BI's **PBIR (Power BI Enhanced Report Format)** and Microsoft's **Fluent2** theme (`Fluent2-CY26SU10`), making it easy to export to `.pbip` for Git version control.

---

## Quick Start

### Prerequisites
* **OS:** Windows (required for Power BI Desktop)
* **Software:** [Power BI Desktop](https://microsoft.com) (latest release recommended for full PBIR support)

### Installation & Launch
1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd <your-repository-folder>
   ```
2. **Open the report:**
   ```powershell
   start Udemy__jkNJF.pbix
   ```
   *(Or double-click `Udemy__jkNJF.pbix` in File Explorer.)*
3. **Explore & Slice:** Use the report slicers to filter by **Subject**, **Instructional Level**, **Paid vs. Free**, and **Publication Year**.

---

## Report Architecture (4 Pages · 27 Visuals)

[Placeholder: Architecture diagram showing Data Source → Semantic Model (`Udemy` table + DAX Measures) → 4 Report Pages]

| Page | Page ID | Visuals | Analytical Focus |
| :--- | :--- | :---: | :--- |
| **1. Executive Overview** | `03988b6a...` | 9 | Headline KPI cards, enrollment and catalog growth trends, and top-level subject comparisons. |
<img width="640" height="361" alt="4" src="https://github.com/user-attachments/assets/28bdc506-973e-4b5b-8aa5-696c6a8bae76" />

| **2. Subject & Pricing Analysis** | `951d1422...` | 10 | Category breakdowns, paid vs. free splits, price tiers, and instructional level distribution. |
<img width="649" height="361" alt="5" src="https://github.com/user-attachments/assets/2d8c2758-0e61-458e-bf08-764c05afc1dd" />

| **3. Content & Engagement** | `807fc051...` | 5 | Impact of course duration and lecture counts on reviews and subscriber conversion. |
<img width="642" height="373" alt="6" src="https://github.com/user-attachments/assets/ac9cdce7-a23a-41a5-9f26-78a8f3c6d834" />

| **4. Course Detail / Drill-Through** | `519d8268...` | 3 | Granular course-level lookup table and targeted drill-through metrics. |
<img width="649" height="365" alt="7" src="https://github.com/user-attachments/assets/e1be3571-0975-4fa4-8b93-deee6a5c61bf" />


---

## Data Model & DAX Measures

### Dataset Schema
* **Source:** `[Insert Dataset Name & Source Link]`
* **Grain:** One row per course (`course_id`)
* **Core Columns:** `course_id`, `course_title`, `subject`, `level`, `is_paid`, `price`, `num_subscribers`, `num_reviews`, `num_lectures`, `content_duration`, `published_timestamp`

### DAX Measure Reference
```dax
// Volume & Engagement
Total Courses = DISTINCTCOUNT('Udemy'[course_id])
Total Subscribers = SUM('Udemy'[num_subscribers])
Total Reviews = SUM('Udemy'[num_reviews])

// Averages & Ratios
Avg Course Price = AVERAGE('Udemy'[price])
Avg Subscribers per Course = DIVIDE([Total Subscribers], [Total Courses], 0)
Review Conversion Rate = DIVIDE([Total Reviews], [Total Subscribers], 0)

// Estimated Revenue (Paid Courses)
Estimated Gross Revenue =
SUMX(
    FILTER('Udemy', 'Udemy'[is_paid] = TRUE()),
    'Udemy'[price] * 'Udemy'[num_subscribers]
)
```

---

## Design & Git Workflow

* **Visual Hierarchy & Styling:** Uses an inverted-pyramid layout (KPIs on top, breakdowns in the center, granular tables in drill-throughs) styled with `Fluent2-CY26SU10` and custom Udemy branding (`Udemy_logo`).
* **Source Control Tip (`.pbip`):** To track visual and semantic model diffs in Git, open the file in Power BI Desktop and select **File → Save As → Power BI Project (`*.pbip`)** to generate plain-text `.tmdl` and `.json` definitions.

---

## Repository Structure

```text
├── Udemy__jkNJF.pbix          # Main Power BI Desktop report (PBIR format)
├── assets/
│   └── dashboard-overview.png # Main dashboard preview screenshot
└── README.md                  # Project documentation
```

---

## Roadmap

* [ ] Consolidate slicers into a unified, synced filter bar across Pages 1–3.
* [ ] Add a dynamic **"Last Refreshed"** timestamp card in the report header.
* [ ] Normalize visual density to 5–7 visuals per page for faster executive scanning.

# Navigate 360 Intake Reporting & Consolidated Outreach

## Executive summary

Navigate 360's intake survey collects student needs across a wide range of
support categories in a single 20-question survey. Its built-in outreach
automation doesn't scale to that: as configured, it sends one email per
question, so a student flagged for several kinds of support in one
submission could end up with as many as 20 separate emails at once.

Instead, I built a Power Automate flow with conditional logic that
consolidates every resource a student selected into one unique email — and a
reporting pipeline behind it, joining survey responses with contact and
academic data in R and reporting it out through Power BI, so departments can
also see and follow up with the students who need them.

## The problem

- The survey's native automation sends outreach per question, not per
  student, so one submission could trigger up to 20 emails to the same
  student
- Navigate 360 has limited flexibility for building department-specific
  views or reports natively
- 20 questions span many different kinds of support, so no single department
  owns the data — each question needed to be routed to whoever actually
  handles that kind of request

## What I built

**Consolidated email generation (Power Automate).** Rather than Navigate
360's native per-question automation, I built a Power Automate flow with a
fairly involved set of conditional logic: it takes every resource a student
selected and merges them into one unique, HTML-based email instead of
sending one per resource. HTML also gave better accessibility and a more
professional look than the Word mail-merge approach I'd used before it — and
critically, it's much easier for departments to update when they want to
change their own messaging, whereas editing the old Word mail-merge
templates directly risked breaking them outright.

**Data pull & join (R).** To drive both the emails and the reporting, I pull
a limited report containing only student name, ID, and email per question,
and join that in RStudio against a separate table of student contact and
academic information — enough to make each response usable without carrying
more student data through the pipeline than necessary.

**Statistical analysis (R).** Beyond the join, I used the same dataset to
look for patterns: checking for correlation between the resources a student
requests and their academic data (like GPA), and running association
analysis on the resource selections themselves — if a student selects one
resource, how much more likely are they to also select another. That tells
departments which resources tend to show up together, not just how many
requests each one gets.

**First iteration: weekly Excel reports.** Early on, I queried the limited
report weekly in RStudio, sorted the 20 questions into the department that
owns each one, and used R to generate an Excel report per department. Some
departments still prefer these today — they pull the raw data straight into
visuals they've already built for themselves.

A simplified version of that department-grouping logic looked something like
this:

```r
library(dplyr)
library(tidyr)
library(readxl)

# One row per student, one 1/0 column per resource (R001...R020)
responses <- read_excel("navigate360_limited_report.xlsx")

# Which department(s) own each resource -- a resource can map to more than one
resource_map <- read_excel("resource_department_mapping.xlsx")

# Contact + academic info, joined in separately from the limited report
student_info <- read_excel("student_contact_academic.xlsx")

department_report <- responses |>
  pivot_longer(
    cols = starts_with("R0"),
    names_to = "ResourceID",
    values_to = "Requested"
  ) |>
  filter(Requested == 1) |>
  inner_join(resource_map, by = "ResourceID") |>
  inner_join(student_info, by = c("StudentID", "StudentEmail")) |>
  arrange(DepartmentID, StudentName)

# One workbook per department, ready to hand off or drop into Power BI
department_report |>
  group_by(DepartmentID) |>
  group_walk(~ writexl::write_xlsx(.x, paste0("reports/", .y$DepartmentID, "_weekly.xlsx")))
```

Each department's sheet is laid out with the resource questions first — marked
`YES` and highlighted green when a student answered that question, blank
otherwise — followed by the student's contact info, so a department can scan
straight across a row and act on it. The color itself was chosen and checked
for accessibility (contrast, not just color alone) using an R package for
styled Excel output:

```r
library(openxlsx)

wb <- createWorkbook()
addWorksheet(wb, "Weekly Report")

# Accessible fill/text pairing -- checked for contrast, and paired with the
# "YES" text itself so the flag doesn't rely on color alone
yes_style <- createStyle(
  fgFill = "#C6E9C6",
  fontColour = "#1B5E20",
  textDecoration = "bold",
  halign = "center"
)

writeData(wb, "Weekly Report", department_report)

for (col in resource_columns) {
  conditionalFormatting(
    wb, "Weekly Report",
    cols = col, rows = 2:(nrow(department_report) + 1),
    rule = '=="YES"',
    style = yes_style
  )
}

saveWorkbook(wb, "reports/weekly_report.xlsx", overwrite = TRUE)
```

**Now: Power BI with a department/question mapping.** Because Navigate 360
itself can't slice reporting by department, I moved this into Power BI,
backed by a mapping table that does two things: routes each of the 20
questions to the department responsible for it, and controls which
department sees which slice of the report.

**Self-service outreach.** Each department also gets its own view into the
dashboard with a dropdown to select a student — set up like a profile page —
so they can see exactly what that student needs and do any additional,
targeted outreach themselves.

## Workflow

```
              Navigate 360 intake survey
           (student selects resources across
                    20 questions)
                        |
        +----------------+-----------------+
        |                                   |
        v                                   v
  Power Automate                    R: pull + join
  (conditional logic merges          (limited report +
   selections into ONE email)        contact/academic data)
        |                                   |
        v                                   |-- saved weekly (builds a
  Student gets one                          |   history Navigate 360
  consolidated email                        |   doesn't keep) and used for
  (not one per resource)                    |   correlation/association
                                             |   analysis on selections
                                             v
                              +-------------+--------------+
                              |                             |
                              v                             v
                    Weekly Excel reports           Power BI
                    (still used by some       (dept/question mapping table)
                     departments)                           |
                                                              v
                                                   Department self-service
                                                   dashboard (per-student
                                                   dropdown -> own outreach)
```

### Zooming in: the Power Automate flow itself

Each row the flow reads in looks like `Student Name | Student Email | R001 |
R002 | ... | R020`, where each resource column is a `1` (requested) or `0`
(not requested). From there:

```
                Trigger: new/updated row
        (student name, student email, then R001-R020
              as 1 = requested, 0 = not requested)
                          |
                          v
                Initialize variable
                 EmailBody = ""
                          |
                          v
              +---------------------------+
              |  Condition: R001 = 1 ?     |
              +---------------------------+
               Yes |                 | No
                   v                 v
        Append R001's HTML      (do nothing --
        block to EmailBody       fall through to
                   |              next condition)
                   +--------+--------+
                            |
                            v
              (repeat one Condition + Append
               step per resource, R002...R020)
                            |
                            v
                 Compose final HTML email
              (EmailBody dropped into the
                   email template)
                            |
                            v
              +---------------------------+
              |  Condition: EmailBody      |
              |  is empty?                 |
              +---------------------------+
               Yes |                 | No
                   v                 v
        (skip -- no resources    Send an email (V2)
         requested, don't         To: student email
         send an email)
```

## What the dashboard shows

- A **poll chart** — a bar graph of all 20 resource questions, showing how
  many students requested each one
- A **total students reached** figure, tracking overall reach across the
  whole intake
- A **weekly outreach trend**, showing total students reached broken out by
  week
- A **department breakdown**, showing total students reached per department

## Why it works

**One consolidated email beats twenty granular ones.** Twenty separate
emails from one submission would have been easy for a student to glaze over
and miss the very resources they'd asked for. One email with everything they
requested is easier to actually read, which means more students engaging
with the resources they signed up for in the first place.

**Meeting departments partway.** HTML email through Power Automate is far
easier for departments to keep current than the mail-merge templates that
came before it, and some teams still prefer working from raw Excel exports
over Power BI — this doesn't force everyone onto the same tool before it'll
give them anything.

**Self-service reporting scales better than centralized outreach.** Handing
departments a dashboard where they can look up their own students means
follow-up outreach isn't bottlenecked by one person or one shared inbox.

**Weekly snapshots create a history Navigate 360 doesn't keep.** Navigate
360 overwrites survey data in place, with no built-in way to see how a
student's responses changed over time. Downloading and keeping each weekly
pull means that history exists somewhere instead of disappearing every time
a student updates their answers.

**Understanding what goes together helps departments plan, not just react.**
Correlation and association analysis on top of the reporting means
departments aren't only seeing volume — they can see which needs tend to
co-occur and prepare for that combination ahead of time.

## Technologies

R / RStudio · Power Automate · Power BI · Excel · Navigate 360 ·
HTML / JavaScript

# Application Status Tracker (VBA / Excel)

## Executive summary

Applicants to an admissions office were getting denied or flagged incomplete
for avoidable reasons — a skipped selection, a forgotten upload — and had to
resubmit. When one of them called in to ask what was going on, admissions
staff had no fast way to see where their application actually stood or what
specifically was missing, so the answer was usually just "it's still
processing."

This was one of my first projects in the workforce: a VBA-built tool on top
of an Excel tracker that let staff search for a student by name or ID, pull
up their row directly, and see (or update) exactly which step they were on
and what they still needed to submit. It's an old project by now, but it's
also the one that got me hooked on working with data in the first place.

## The problem

- Applications were being denied or held up for avoidable reasons — a
  missed selection or a missing upload — and applicants often didn't find
  out until it was already a problem
- When a student called to check their status, admissions staff had no
  quick way to find their record or see where the application actually
  stood
- Without visibility into *where* an application stalled, staff could only
  tell callers "still processing," not what was actually wrong
- Left alone, a missing step could mean a student didn't find out until
  their application was returned to them, or worse, until they tried to
  register for classes and couldn't

## What I built

**Search & lookup.** Staff could type a student's name or ID into a search
box and pull up that student's row directly, instead of scrolling through a
full list of applicants while someone was on the phone.

**A menu for updates.** Rather than having staff edit spreadsheet cells by
hand, a menu built into the tool let them enter or update an applicant's
status — a smaller surface for mistakes than editing raw rows directly.

**Two ways to work.** Staff could update a student's row directly once
they'd found it through search, or go through the menu — whichever fit how
they were already working that day.

## Workflow

```
                 Student submits application
                    (multi-step process)
                              |
                              v
                Application missing a step
             (skipped selection or missing upload)
                              |
              +----------------+-----------------+
              |                                   |
              v                                   v
      Student calls in to             Staff proactively review
        check on their status          incomplete applications
              |                                   |
              +----------------+-----------------+
                              |
                              v
                Staff search the tracker
                 by student name or ID
                              |
                              v
                Tracker shows exact step
               and what's still missing
                              |
              +----------------+-----------------+
              |                                   |
              v                                   v
      Staff update the row              Staff update through
           directly                       the menu
              |                                   |
              +----------------+-----------------+
                              |
                              v
                Student is told exactly
                 what to fix, and when
                              |
                              v
              Student resolves it in time --
              registration goes off without a hitch
```

## Why it works

**Students get a clear next step, not just reassurance.** Being able to say
exactly what's missing and which step an application is on means a call
actually resolves something, instead of ending with "it's still processing."

**Catching it early beats finding out at registration.** A student who
hears what's missing while there's still time to fix it can register right
on schedule — instead of finding out only when registration itself is what
stops them.

**A guided menu builds confidence in the data.** Updating through a menu
instead of raw cells means staff can trust that what the tracker shows is
accurate, and make updates without worrying about disturbing anything else
on the sheet.

**A quick search means staff can focus on the person, not the search.**
Pulling up a student's record by name or ID in seconds means staff can give
a caller their full attention instead of hunting for the right row while
someone waits.

## Technologies

VBA · Excel

# Department Outreach Request System

## Executive summary

Department directors needed a way to request student outreach — email,
announcement, text message, or a Navigate 360 "journey" — for their
students. There was no shared intake process, so there was no visibility
into who was requesting what: two departments could unknowingly target the
same students with overlapping or duplicate messaging in the same week.

I designed and built an intake-to-reporting pipeline: a Microsoft Forms front
end with conditional logic, Power Automate routing and generation in the
middle, and a Power BI dashboard for ongoing visibility.

## The problem

- No single point of intake — requests arrived by email, in person, or not at
  all until a campaign was already half-built
- No visibility across departments — nothing surfaced when two departments
  targeted overlapping populations
- No consistent record of what was requested, by whom, or when

## What I built

**Intake.** A Microsoft Forms survey built to make requesting outreach simple
for directors: pick the outreach type first (email, announcement, text, or
Navigate 360 journey), and tree logic quietly handles the rest — showing only
the follow-up questions relevant to that channel, so a text campaign never
asks for email subject-line copy and an announcement never asks for SMS
character limits.

**Routing.** Every submission triggers a Power Automate flow that assembles a
dynamic HTML email, using the same conditional logic as the form so the email
only includes fields from the branch the director actually filled out — no
blank leftover fields from a tree they didn't take. It reads like a clean,
purpose-built system notification rather than a generic form dump, and it
routes straight to the Navigate 360 admin who builds the actual campaign.

**Reporting.** In parallel, submissions populate a Power BI dashboard built
around request type as the primary view — with a department breakdown shown
alongside as a bar chart — so the team can see outreach volume and activity
across campus without asking anyone for a status update.

**The one thing I didn't automate — on purpose.** Campaign *building* stays
manual. That's a deliberate checkpoint: it's the moment the Navigate 360
admin can catch two departments about to message the same students and merge
the requests before anything reaches a student's inbox. Automating that step
away would have removed the only place in the process where duplication
actually gets caught.

## What the dashboard shows

- A **request-type view** (the primary lens) showing volume by outreach
  channel — email, announcement, text, Navigate 360 journey
- A **department bar chart** showing which departments are submitting
  requests and how often
- A **word cloud** that displays targeted outreach topics — first-generation
  student resources, tutoring, workforce programs, career services, and
  other Navigate 360 journeys requested

## Outcomes

- Replaced an informal, ungoverned request process with a single structured
  intake point
- Limited the follow-up emails and meetings needed to act on each request
- Created department- and channel-level visibility into outreach activity
- Reduced the risk of duplicate or overlapping messaging reaching the same
  students

## Why it works

**A shared intake form is itself the governance mechanism.** The value
wasn't in any single automation step — it was in forcing every request
through one place where it could be seen.

**The manual checkpoint is where quality control happens.** Keeping the
campaign build itself manual gives the Navigate 360 admin one last look
before anything reaches a student — enough to catch two departments about to
message the same people and merge the requests, without slowing down
anything else in the pipeline.

**Reporting doubles as a way to tell the story of what's working.** The
Power BI dashboard isn't just an operational tracker — it gives leadership
something concrete to point to: which channels and topics students are
actually being reached through, and how adoption is growing across
departments. Navigate 360 itself tracks student engagement with each
journey, and the admin can see that directly there — this dashboard's job is
different: showing that the intake and routing process behind it is running
well, so more of that outreach actually reaches students instead of getting
lost or duplicated along the way.

## Technologies

Microsoft Forms · Power Automate · Power BI · Navigate 360 · HTML / JavaScript

# Meeting Notes 


## Meeting 1 Notes +  Vision: Job Market Skill Tracker (prototype by Thais)
A dashboard exploring how employer skill/technology requirements for a given track
(AI Engineering, ML Engineering, Data Science) evolve over time, not just which skills are most frequent on average.

Plan: start with one track (e.g. AI Engineering), extend the data pipeline to the others later, as a group decision.

App Features:
- **Skill demand evolution**: % of postings mentioning each skill over time, default top 5 skills, quarterly grouping, 2-year range
- **Filters**: monthly/quarterly/yearly grouping, adjustable date range, skill picker
- **Skill frequency ranking**: bar chart ranking skills by frequency across the selected period 
- **Supporting data**: postings-analyzed count per period, example postings

Note: the "postings analyzed" count display may get cluttered at monthly granularity over multiple years - maybe move it into chart tooltips or a secondary chart instead.



> People have already done this, maybe we should build on top of it ("[career-ops](https://career-ops.org/)") - suggested by Kiril
- use "career-ops" as the structural reference
- Review what already exists (career-ops) first
- Get alignment on what the end result should look like, and on everyone's interests/what they want out of the project

> Oliver has done some data scraping for his project, can share the data for this project
- but it is two months old,  
- external data providers like Lightcast (https://lightcast.io/our-data/api/menu#job-postings) can provide historical data if we're willing to go through a sales rep 
- DataCamp also provides a similar job market analysis (not exactly the same) that may be useful to guide our direction (https://media.datacamp.com/cms/wp-the-state-of-ai-careers-2026-2-compressed.pdf) 

- **First part: matching** — job descriptions + your profile/resume → "Am I a good
  fit?"
- **Then**: resume building, etc.
- **How**: make it user-friendly, leverage what others have already built rather than starting from scratch

### Timeline discussed
- Week 1: Alignment - agree on concepts
- Week 2: Get a skills taxonomy (can use Marina's skill-tracker)
  - How to get data
  - How to make it dynamic: not a static list — as the job market changes, required skills evolve too, so the system needs the ability to ingest new info over time
- 3 weeks: MVP
- 3 months: production-ready, support 100–1,000 users

### Unresolved concerns 
- Summarizing a large volume of info — approach not yet clear
- Maybe what people actually care about is just the backend
- Scraping the internet for job data is not easy — real data source still unsolved


## Meeting 2 Notes

### Meeting Goals and Check-In

- Goal: get people started on tasks and check in on progress/research from the past two weeks
- GitHub issues posted to help get started; everyone encouraged to refine or add their own
  - GitHub: https://github.com/ai-ml-builders/job-skill-tracker
- Two workstreams can run in parallel: data collection and skills list
- Thais couldn’t join but will post her project updates in the group chat

### Scope and Vision Alignment

- **#1 priority:** narrow scope to AI engineering jobs only first, then generalize once pipeline is working
- Carol pushed strongly for defining requirements before building
  - Functional requirements identified so far: dynamic data pipeline, skills demand evolution over time, interactive filters, skill frequency ranking
  - User accounts: deferred (not MVP priority)
  - Nonfunctional requirements (latency, storage type, number of users) to be defined alongside
- Divya suggested framing requirements from the user perspective first, then mapping to technical requirements
  - Example: “as a user, I want to filter by time range and role to see ranked skills”
  - This also informs what metadata and NLP features to extract from job descriptions
- Oliver flagged a key concern: limited historical data makes it hard to validate the first prototype
  - Current sources only go back to September; anything older requires paid access via sales reps
- Azure flagged as potentially better than AWS for AI workloads (based on a supervisor’s input)
  - Dashboard options: Power BI (drag-and-drop, easier Azure integration) vs. Plotly Dash (code-based, more customizable, easier to integrate chatbot/OpenAI APIs)
  - Decision deferred; Divya to research architecture and present at next meeting

### Data Sources (Issue #5)

- Oliver’s dataset: ~13,000 postings, actively updated nightly via AWS scraper (midnight, ~cents/month)
  - Sources: Ashby, Greenhouse, Lever (free APIs); plus a curated job board aggregator
  - Currently covers only 6 companies; can be expanded
  - Code is open source on Oliver’s GitHub; AWS bucket access available to share
- Metrics for a good data source:
  - Publication dates spread over at least a year
  - Full description text for skill extraction
  - Enough AI engineering postings per quarter for percentages to be meaningful
  - Terms that allow intended use
- Candidate sources:
  - Kaggle LinkedIn postings (124k+, 2023-2024, frozen/scraped): https://kaggle.com/datasets/arshkon/linkedin-job-postings
  - TheirStack API (since 2021, commercial): https://theirstack.com/en/job-posting-api
  - USAJOBS Historic API (multi-year, free, US federal only, limited fields): https://developer.usajobs.gov/API-Reference/GET-api-HistoricJoa
  - Lightcast (historical, needs a sales rep)
- Fresh/dynamic data can come later once the pipeline is working

### Skills List and Later Roadmap

- Skills list (Issue #4) can be built independently of data collection
  - Reach out to Marina for access to her skill tracker
- Later: Resume Matching via career-ops
  - Evaluates listings against a CV using a five-dimension rubric plus holistic global score (1-5)
  - Generates ATS-optimized PDF resumes per role
  - Drafts answers to open-ended application questions on Greenhouse, Ashby, and Lever
  - Scans 150+ job sources zero-token; tracks pipeline in a Go-based terminal dashboard

### Next Steps

- **Post MVP vision in the group chat by end of next week (all members)**
  - Palak will open a dedicated thread; everyone shares their dashboard sketch or diagram so the group can compare and align on scope before the two-week sync.
- **Share GitHub username in the group project chat**
  - Needed so Palak can add contributors to the repo.
- **Share Oliver's dataset and AWS bucket access in the group chat (Oliver)**
  - Miroslav (and others) can use it as a reference or starting point for the data pipeline.
- **Draft overall architecture proposal (Divya)**
  - Review all project documentation, then present a proposed architecture at the next meeting, covering cloud platform choice and dashboard integration options.
- **Post today's meeting notes to the GitHub notes document (Palak)**
  - Include data source links and a summary of what was discussed.
- **Reach out to Marina about the skills list (Palak)**
  - Get access to or permission to use her skill tracker for Issue #4.
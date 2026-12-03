# Meeting 1 Notes + Vision — AIML Group Project


## Vision: Job Market Skill Tracker (prototype by Thais)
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
- Week 1: Alignment — agree on concepts
- Week 2: Get a skills taxonomy (can use Marina's skill-tracker)
  - How to get data
  - How to make it dynamic: not a static list — as the job market changes, required skills evolve too, so the system needs the ability to ingest new info over time
- 3 weeks: MVP
- 3 months: production-ready, support 100–1,000 users

### Unresolved concerns 
- Summarizing a large volume of info — approach not yet clear
- Maybe what people actually care about is just the backend
- Scraping the internet for job data is not easy — real data source still unsolved



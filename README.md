# sf30-talentbridge

30-day Salesforce challenge: building a recruitment app for TalentBridge, a staffing agency.
## Learning log
- **Day 1:** Set up my Developer Edition org, set the time zone to Asia/Kolkata and created
  two client Accounts (Nimbus Software, Orbit Fintech).
- **Day 2:** Built the Job Opening custom object with Client, Status and Min Experience fields, added three jobs and an Open Jobs list view. 
- **Day 3:** Built Candidate and the Application junction object with two master-detail fields, and added an Applicant Count roll-up on Job Opening. 
- **Day 4:** Added validation rules (no negative experience, no new applications on closed jobs) and a Meets Experience checkbox formula on Application. 
- **Day 5:** Created a Hiring Manager user, made Application Stage read-only with field-level security, and built TB Hiring Manager and TB Recruiter permission sets. Tested both by logging in as the user.
- **Day 6:** Built a record-triggered Flow (Interview Reminder) that creates a High-priority "Schedule interview" task due in 2 days when an Application moves to Interview. Tested it and used Debug on a record that didn't qualify.
- - **Day 7:** Loaded candidates with Apex. A plain `insert` failed all-or-none because of my validation rule; fixed it with `Database.insert(list, false)`, logged the bad row and created applications for the good ones.


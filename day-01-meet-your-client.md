# Day 1: Meet Your Client, TalentBridge

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Week 1:** Platform Basics · Day 1 of 30
**Project:** TalentBridge Recruitment App

## Goal of the day
Get a free Salesforce org and set it up for a recruitment agency. For the next 30 days I am the Salesforce developer for **TalentBridge**, a Hyderabad staffing agency that places IT people with client companies. Today they track jobs and candidates in spreadsheets. By Day 30 I will have built their recruitment app.

TalentBridge is a fictional company made up for this challenge.

---

# Part 1: Concepts I learned

## 1. What is Salesforce?
Salesforce is a cloud-based CRM (Customer Relationship Management) platform used to manage customers, business data and processes.

## 2. What is a Salesforce Org?
An Org (Organization) is an individual Salesforce environment where we create applications, manage data and configure settings.

## 3. Salesforce interface

| Component | Purpose |
|---|---|
| App Launcher | Opens Salesforce applications |
| Sales App | Manages sales-related records |
| Setup | Administration and configuration |
| Quick Find | Quickly searches Setup options |
| Object Manager | Creates and manages objects |

## 4. What is an Object?
An Object is similar to a database table. It stores related information.

**Types of objects:**
- **Standard Object:** provided by Salesforce (Account, Contact, Lead).
- **Custom Object:** created by users to meet business requirements.

## 5. What are Fields and Records?
- **Field:** similar to a database column.
- **Record:** similar to a database row.

**Example: Account object**

| Account Name | Phone |
|---|---|
| Nimbus Software | +91 90000 00001 |
| Orbit Fintech | +91 90000 00002 |

Here:
- Account = Object
- Account Name, Phone = Fields
- Nimbus Software, Orbit Fintech = Records

## 6. What is an Account object?
Account is a standard Salesforce object used to store information about companies or organizations.

**In TalentBridge:**
- Nimbus Software is a client company.
- Orbit Fintech is a client company.

## 7. Company Information
Company Information shows details about the org, such as:
- Organization ID
- Organization Edition (mine is **Developer Edition**)
- Storage information
- Company details

## 8. Time zone
Configured the Salesforce user time zone to **(GMT+05:30) India Standard Time (Asia/Kolkata)**. Correct time zone settings help display dates and times according to the user's location.

## 9. GitHub learning log
Created a public repository named `sf30-talentbridge`.

**Purpose:**
- Maintain daily learning notes.
- Store project screenshots.
- Track project progress.
- Showcase practical work to recruiters.

## 10. Important navigation paths

| Task | Navigation |
|---|---|
| Open the Sales app | App Launcher → Sales |
| Open Setup | Gear icon → Setup |
| Organization Edition | Setup → Company Information |
| Explore objects | Setup → Object Manager → Account |
| Set time zone | Avatar → Settings → Language & Time Zone |
| View Accounts | Sales app → Accounts |
| Check storage | Setup → Storage Usage |

---

# Part 2: Practical steps

## 1.1 Sign up
1. Went to **developer.salesforce.com/signup** and filled in the form with my real email, because the login link is sent there.
2. Chose a username that looks like an email but doesn't have to be one, ending in `@sf30.dev`. I wrote it down privately.
3. Opened the email, set my password and logged in.

## 1.2 Find my way around
1. Opened the **App Launcher** (9-dot grid, top left) and opened the **Sales** app.
2. Opened **Setup** (gear icon, top right) and used **Quick Find** to open **Company Information**. Noted my Organization Edition.
3. Opened **Object Manager** and clicked **Account**. In TalentBridge's app, an Account is a client company that hires through the agency.

## 1.3 Add the first clients

### Time zone
1. Went to **Avatar → Settings → Language & Time Zone**.
2. Set **Time Zone** to **(GMT+05:30) India Standard Time (Asia/Kolkata)**.
3. Two entries say India Standard Time, so I picked **Kolkata**, not Colombo.
4. Clicked **Save**.

<img width="1118" height="601" alt="Screenshot 2026-12-14 123442" src="https://github.com/user-attachments/assets/9187e7ab-c277-4547-8333-e06ab90e03b7" />


### Accounts
Created two Accounts, each with a phone number and a website. These are TalentBridge's clients for the whole challenge.

| Account Name | Phone | Website |
|---|---|---|
| Nimbus Software | +91 90000 00001 | www.nimbussoftware.example.com |
| Orbit Fintech | +91 90000 00002 | www.orbitfintech.example.com |

<img width="1119" height="600" alt="Screenshot 2026-12-14 123244" src="https://github.com/user-attachments/assets/66030df0-b59f-45e6-ba88-b8f3038fece3" />


## 1.4 Start the learning log
1. Created a free account on github.com.
2. Created a public repository named **sf30-talentbridge** with a README.
3. Added a line for Day 1 in the README, with what I set up and one thing I learned. I will add a line every day, and real code from Week 4.

---

## What I built
- A free Salesforce Developer Edition org
- Two client Accounts: Nimbus Software and Orbit Fintech
- India Standard Time (Asia/Kolkata) as my time zone
- A public GitHub learning log for all 30 days


## Biggest learning
Salesforce objects organize business data like database tables, and records represent individual entries.

---

## Bonus challenge: storage

**Where can I see how much data storage my org has used?**
Setup → Quick Find → **Storage Usage**.

**Limits and usage in my org:**

| Storage type | Limit | Used | Percent used |
|---|---|---|---|
| Data Storage | 5.0 MB | 72 KB | 1% |
| File Storage | 20.0 MB | 0 B | 0% |
| Big Object Storage | 1,000,000 | 0 | 0% |

<img width="1119" height="601" alt="Screenshot 2026-12-14 123558" src="https://github.com/user-attachments/assets/684593c7-208e-4a26-ab49-2e81124a017c" />

**Why might a recruitment agency care about storage?**
Candidates, job openings, applications and communication all create records, and résumés and offer letters use file storage. If storage fills up, recruiters can't save new records or upload files, which delays hiring. Monitoring it helps the agency clean up duplicates, archive old data and plan for more capacity.

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| CRM | Customer Relationship Management |
| Org | Salesforce environment |
| Object | Database table |
| Field | Database column |
| Record | Database row |
| Standard Object | Provided by Salesforce |
| Custom Object | Created by users |
| Account | Stores company information |
| Setup | Configuration area |
| Object Manager | Manages objects |

## Interview questions

**Q1. What is Salesforce?**

Salesforce is a cloud-based CRM platform used to manage customer relationships and business processes.

**Q2. What is an Org?**

An Org is an individual Salesforce environment used to store data and configure applications.

**Q3. What is an Object?**

An Object is similar to a database table that stores related information.

**Q4. What is the difference between Standard and Custom Objects?**

Standard Objects are provided by Salesforce, whereas Custom Objects are created to meet specific business requirements.

**Q5. What is an Account?**

Account is a standard Salesforce object used to store company or organization details.

**Q6. What is the difference between a Field and a Record?**

A Field represents a column, whereas a Record represents an individual row of data.

**Q7. What is Object Manager?**

Object Manager is used to create, customize and manage Salesforce objects.

**Q8. What did you build?**

A recruitment app for a staffing agency, which starts with client Accounts.

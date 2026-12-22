# Day 2: Job Openings

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Week 1:** Platform Basics · Day 2 of 30
**Project:** TalentBridge Recruitment App

## Goal of the day
Build the first custom object for TalentBridge. The client brief: *"Our clients send us job openings by email and we lose track of them. We need one place for every opening, which client it is for, how much experience it needs, and whether it is still open."*

---

# Part 1: Concepts I learned

## 1. What is a Custom Object?
A Custom Object is an object that I create to store data that the standard objects (Account, Contact, Lead) don't cover. A job opening is a good example, because TalentBridge needs to track it and Salesforce has no standard object for it.

## 2. Label vs API name
- **Label:** the name users see on screen, such as `Job Opening`.
- **API name:** the identifier that code and integrations use, such as `Job_Opening__c`.
- The suffix `__c` marks a custom object or custom field.

## 3. Record Name
Every object has a Record Name field that identifies each record. For Job Opening, the Record Name is **Job Title** (data type Text), so each record is shown by its title.

## 4. Options ticked when creating the object

| Option | Purpose |
|---|---|
| Allow Reports | Lets me build reports on this object |
| Allow Activities | Lets me link tasks and events to its records (used on Day 6) |
| Allow Search | Includes its records in Salesforce search |
| Launch New Custom Tab Wizard | Creates a tab so users can open the object |

## 5. Field types used

| Field | Type | Purpose |
|---|---|---|
| Client | Lookup Relationship to Account | Links a job to the client company |
| Status | Picklist | Gives a fixed set of values: Open, On Hold, Closed |
| Min Experience | Number (2 digits, 1 decimal) | Stores the minimum years of experience |

## 6. What is a Lookup Relationship?
A Lookup is a loose link between two objects. Each Job Opening points to one Account, so a client's jobs appear in a related list on the Account page.

## 7. What is a Picklist?
A Picklist field lets users choose from a fixed list of values. The first value can be used as the default, so every new job starts as **Open**.

## 8. What is a List View?
A List View is a filtered, sorted table of records. **Open Jobs** shows only jobs where Status equals Open, with the columns Job Title, Client and Min Experience.

## 9. What is a Related List?
A Related List shows the child records connected to the record I'm viewing. On a client Account, the Job Openings related list shows every job for that client.

## 10. Important navigation paths

| Task | Navigation |
|---|---|
| Create a custom object | Setup → Object Manager → Create → Custom Object |
| Add a field | Object Manager → Job Opening → Fields & Relationships → New |
| Open the Job Openings tab | App Launcher → Job Openings |
| Create a list view | Job Openings tab → List View Controls (gear) → New |
| See jobs for a client | Accounts → Nimbus Software → Related |

---

# Part 2: Practical steps

## 2.1 Create the object
1. Went to **Setup → Object Manager → Create → Custom Object**.
2. Set **Label** to `Job Opening` and **Plural Label** to `Job Openings`. The API name became `Job_Opening__c`.
3. Set **Record Name** to `Job Title` with data type **Text**.
4. Ticked **Allow Reports**, **Allow Activities**, **Allow Search** and **Launch New Custom Tab Wizard**.
5. Clicked **Save**, then picked a Tab Style. The Briefcase style wasn't available, so I chose [your tab style].
6. Clicked **Next → Next → Save**.


## 2.2 Add the fields
Went to **Object Manager → Job Opening → Fields & Relationships → New** for each field.

1. **Client:** Lookup Relationship, related to **Account** (`Client__c`).
2. **Status:** Picklist with the values **Open, On Hold, Closed**, with Open as the default (`Status__c`).
3. **Min Experience:** Number, length 2, 1 decimal place (`Min_Experience__c`), in years.

<img width="1118" height="599" alt="Screenshot 2026-12-14 131900" src="https://github.com/user-attachments/assets/633eb0c8-27cb-4def-8e42-be50ef466140" />

## 2.3 Add jobs and a list view

### Create three Job Openings

| Job Title | Client | Status | Min Experience |
|---|---|---|---|
| Salesforce Developer | Nimbus Software | Open | 2 |
| QA Engineer | Orbit Fintech | Open | 1 |
| Java Lead | Nimbus Software | Closed | 6 |


### Create the Open Jobs list view
1. On the **Job Openings** tab, clicked the **gear icon** (List View Controls) → **New**.
2. Named it `Open Jobs`.
3. Added the filter **Status equals Open**, and saved the filter.
4. Used **Select Fields to Display** to show **Job Title, Client, Min Experience**.
5. Result: **2 jobs** (Salesforce Developer and QA Engineer). Java Lead is Closed, so it's excluded.

<img width="1118" height="597" alt="Screenshot 2026-12-14 183248" src="https://github.com/user-attachments/assets/9099c311-32fb-4eb3-8729-cd1ced63aaad" />

### Check the related list on the client
Opened **Nimbus Software → Related**. Its Job Openings related list shows **2 jobs**: Salesforce Developer and Java Lead.

<img width="1118" height="601" alt="Screenshot 2026-12-14 183011" src="https://github.com/user-attachments/assets/4cadaeec-3e29-4b06-9da3-f4ac0e53bbc9" />

---

## What I built
- A custom object, **Job Opening**, with a Job Title record name
- Three fields: **Client**, **Status** and **Min Experience**
- Three job openings for Nimbus Software and Orbit Fintech
- An **Open Jobs** list view

## Biggest learning
Create a custom object when the business has something to track that the standard objects don't cover, like a job opening.

---

## Bonus challenge: label vs API name
**Why did we tick Allow Activities?** The answer comes on Day 6.

**One line on the difference between a label and an API name:** a label is the name users see on screen, whereas the API name (such as `Job_Opening__c`) is the identifier that code and integrations use.

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| Custom Object | Stores data the standard objects don't cover |
| Label | Name shown to users |
| API name | Name used by code, ends in `__c` |
| Record Name | Identifies each record (Job Title) |
| Lookup | Loose link to another object |
| Picklist | Field with a fixed list of values |
| List View | Filtered table of records |
| Related List | Child records shown on a parent record |
| Allow Activities | Lets tasks and events link to records |

## Interview questions

**Q1. When do you create a custom object?**

When the business has something to track that the standard objects don't cover, like a job opening.

**Q2. What is the difference between a label and an API name?**

A label is the name users see, whereas the API name is the identifier that code and integrations use, and custom ones end in `__c`.

**Q3. What is a Lookup relationship?**

A Lookup is a loose link between two objects. A record can point to a record of another object, such as a Job Opening pointing to its client Account.

**Q4. What is a Picklist field?**

A field that lets users choose from a fixed list of values, such as Open, On Hold and Closed.

**Q5. What is a List View?**

A saved, filtered table of records with chosen columns, such as Open Jobs.

**Q6. What is a Related List?**

A section on a record page that shows connected child records, such as a client's job openings.

**Q7. What did you build?**

A Job Opening object for a staffing agency, with a client lookup, a status picklist and a minimum experience field.

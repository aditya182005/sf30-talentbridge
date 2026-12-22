# Day 3: Candidates and Applications

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Week 1:** Platform Basics · Day 3 of 30
**Project:** TalentBridge Recruitment App

## Goal of the day
Connect people to jobs. The client brief: *"One candidate can apply for many jobs, and one job gets many candidates."* Salesforce models this many-to-many link with a **junction object**. Today I built Candidate and Application, and a field that counts the applicants on every job.

---

# Part 1: Concepts I learned

## 1. What is a many-to-many relationship?
A relationship where each record on one side can link to many records on the other side, and the other way round. One candidate applies for many jobs, and one job receives many candidates.

## 2. What is a Junction Object?
A Junction Object is a custom object that sits between two objects and connects them. It has **two Master-Detail relationships**, one to each object. In TalentBridge, **Application** is the junction between **Candidate** and **Job Opening**.

## 3. Master-Detail vs Lookup

| | Lookup | Master-Detail |
|---|---|---|
| Connection | Loose | Tight |
| Child without a parent | Allowed | Not allowed |
| If the parent is deleted | The child normally stays | The child is deleted too |
| Roll-Up Summary on the parent | Not available | Available |

## 4. What is a Roll-Up Summary field?
A field on the **master** record that calculates a value from its **detail** records. The types are COUNT, SUM, MIN and MAX. My **Applicant Count** counts the Applications on each Job Opening.

## 5. What is an Auto Number?
A Record Name type that numbers records automatically in a set format. Application uses `APP-{0000}`, starting from 1, so records are named APP-0001, APP-0002 and so on.

## 6. Objects and fields built today

**Candidate** (`Candidate__c`), Record Name: Candidate Name (Text)

| Field | Type |
|---|---|
| Email | Email |
| Phone | Phone |
| Total Experience | Number (2 digits, 1 decimal), `Total_Experience__c` |

**Application** (`Application__c`), Record Name: Application Number (Auto Number)

| Field | Type |
|---|---|
| Job Opening | Master-Detail to Job Opening |
| Candidate | Master-Detail to Candidate |
| Stage | Picklist: Applied, Screening, Interview, Offered, Hired, Rejected (default Applied), `Stage__c` |

## 7. Important navigation paths

| Task | Navigation |
|---|---|
| Create an object | Setup → Object Manager → Create → Custom Object |
| Add a field | Object Manager → object → Fields & Relationships → New |
| Add a Roll-Up Summary | Object Manager → Job Opening → Fields & Relationships → New → Roll-Up Summary |
| Open the Candidates or Applications tab | App Launcher → Candidates / Applications |

---

# Part 2: Practical steps

## 3.1 Candidate

1. Went to **Setup → Object Manager → Create → Custom Object**.
2. Set **Label** to `Candidate` and **Plural Label** to `Candidates`. The API name became `Candidate__c`.
3. Set **Record Name** to `Candidate Name` with data type **Text**.
4. Ticked **Allow Reports**, **Allow Search** and **Launch New Custom Tab Wizard**, then saved and added a tab.
5. Added the fields **Email** (Email), **Phone** (Phone) and **Total Experience** (Number, length 2, 1 decimal place).


## 3.2 Application, the junction object

1. Created a new custom object with **Label** `Application` and **Plural Label** `Applications` (`Application__c`).
2. Set **Record Name** to `Application Number` with data type **Auto Number**, **Display Format** `APP-{0000}` and **Starting Number** `1`.
3. Ticked **Allow Reports**, **Allow Activities** and **Launch New Custom Tab Wizard**, then saved and added a tab.
4. Added the fields in this order:
   - **Job Opening:** Master-Detail Relationship to **Job Opening**
   - **Candidate:** Master-Detail Relationship to **Candidate**
   - **Stage:** Picklist with Applied, Screening, Interview, Offered, Hired, Rejected, with Applied as the default (`Stage__c`)

<img width="1119" height="602" alt="Screenshot 2026-12-14 204425" src="https://github.com/user-attachments/assets/64b993c4-775f-4347-a3a9-c64d5c2cb68d" />

## 3.3 Count the applicants

### Roll-Up Summary field
1. Went to **Object Manager → Job Opening → Fields & Relationships → New → Roll-Up Summary**.
2. Set **Field Label** to `Applicant Count`.
3. Set **Summarized Object** to **Applications** and **Roll-Up Type** to **COUNT**.
4. Saved the field.

<img width="1119" height="602" alt="Screenshot 2026-12-14 204425" src="https://github.com/user-attachments/assets/492926aa-b3fd-42d3-8e43-841f79f5f622" />

### Create three candidates

| Candidate Name | Email | Total Experience |
|---|---|---|
| Priya Sharma | priya.sharma@example.com | 3 |
| Arjun Reddy | arjun.reddy@example.com | 1.5 |
| Sneha Rao | sneha.rao@example.com | 0 |


### Create three applications

| Candidate | Job Opening |
|---|---|
| Priya Sharma | Salesforce Developer |
| Arjun Reddy | QA Engineer |
| Sneha Rao | QA Engineer |


### Check the count
Opened the job records. The **Applicant Count** values are:

| Job Opening | Applicant Count |
|---|---|
| QA Engineer | 2 |
| Salesforce Developer | 1 |
| Java Lead | 0 |

<img width="1119" height="599" alt="Screenshot 2026-12-14 205301" src="https://github.com/user-attachments/assets/61940529-47c7-460a-bf91-83108fe98139" />

---

## What I built
- A **Candidate** custom object with Email, Phone and Total Experience
- An **Application** junction object with two Master-Detail relationships and a Stage picklist
- An **Applicant Count** Roll-Up Summary on Job Opening
- Three candidates and three applications

## Biggest learning
A junction object turns a many-to-many link into two Master-Detail relationships.

---

## Bonus challenge: Roll-Up Summary on Account
I tried to add a Roll-Up Summary field on **Account** that counts its Job Openings.

**Result:** Job Openings isn't available in the list of summarized objects.

**Why:** Account can't count Job Openings with a Roll-Up Summary because they're linked by a lookup, and roll-ups on custom objects need a master-detail relationship.

<img width="1119" height="598" alt="Screenshot 2026-12-14 205627" src="https://github.com/user-attachments/assets/df17e418-dc63-4130-9f3b-297d46e8feee" />

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| Many-to-many | Each side links to many records on the other |
| Junction Object | Sits between two objects, has two Master-Detail fields |
| Master-Detail | Tight link, the child is deleted with its parent |
| Lookup | Loose link, the child can exist alone |
| Roll-Up Summary | Calculates COUNT, SUM, MIN or MAX from child records |
| Auto Number | Record Name numbered automatically, such as APP-0001 |

## Interview questions

**Q1. What is a junction object?**

A custom object with two Master-Detail relationships that connects two objects in a many-to-many relationship. In my app, Application connects Candidate and Job Opening.

**Q2. What is the difference between Lookup and Master-Detail?**

A Lookup is a loose link, and the child can exist without the parent. In Master-Detail the child depends on the parent, is deleted with it, and allows Roll-Up Summary fields on the parent.

**Q3. What is a Roll-Up Summary field?**

A field on the master record that calculates COUNT, SUM, MIN or MAX from its detail records, like the Applicant Count on each job.

**Q4. Why can't Account have a Roll-Up Summary of Job Openings?**

Job Opening is linked to Account by a lookup, and a custom Roll-Up Summary needs a Master-Detail relationship.

**Q5. How do you model a many-to-many relationship in Salesforce?**

With a junction object that has two Master-Detail fields, one to each of the two objects.

**Q6. What is an Auto Number field?**

A Record Name type that numbers records automatically using a format, such as APP-{0000}.

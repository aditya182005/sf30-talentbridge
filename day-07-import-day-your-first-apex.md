# Day 7: Import Day, Your First Apex

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Project:** TalentBridge Recruitment App
**Day 7 of 30**

## Goal of the day
Load the client's candidates with code, watch it fail, and fix it like a professional. The client brief: *"Here are three new candidates for the Salesforce Developer job. Please add them today."* One row had bad data, and my Day 4 validation rule was waiting for it.

---

# Part 1: Concepts I learned

## 1. What is Apex?
Apex is Salesforce's programming language. It runs on Salesforce's servers and can create, read, update and delete records.

## 2. The Developer Console
A built-in tool for writing and running Apex and reading the debug logs. I used the **Execute Anonymous Window** to run code without saving it as a class.

## 3. DML
DML (Data Manipulation Language) are the statements that change data, such as `insert`, `update`, `upsert`, `delete` and `undelete`.

## 4. All-or-none vs partial success

| | `insert people;` | `Database.insert(people, false)` |
|---|---|---|
| Behavior | All-or-none | Partial success |
| If one record fails | Every record is rolled back | The good records save and the bad ones are reported |
| Failure shown as | An exception that stops the code | A result for each record |

## 5. SaveResult
`Database.insert(list, false)` returns one `Database.SaveResult` per record, in the same order as the list.

| Method | Meaning |
|---|---|
| `isSuccess()` | True if that record saved |
| `getErrors()[0].getMessage()` | The reason it failed |

## 6. Why `c.Id != null` works
After a record is saved, Salesforce fills in its `Id`. A record that failed keeps a null Id, so checking `c.Id != null` selects only the saved records.

## 7. A SOQL query in Apex
`[SELECT Id FROM Job_Opening__c WHERE Name = 'Salesforce Developer' LIMIT 1]` finds the job to attach the applications to.

## 8. Debugging
`System.debug(...)` writes a value to the log. Ticking **Debug Only** in the log view shows just those lines.

## 9. Important navigation paths

| Task | Navigation |
|---|---|
| Enable the Developer Console | Setup → Quick Find → Web Console → set Enable Developer Console to Active |
| Open it | Gear icon → Developer Console |
| Run Apex | Debug → Open Execute Anonymous Window → tick Open Log |
| Read debug lines | Tick Debug Only in the log |

---

# Part 2: Practical steps

## 7.1 Turn on the Developer Console
1. Went to **Setup → Quick Find → Web Console** and set **Enable Developer Console** to **Active**.
2. Reloaded the page, then opened **Gear icon → Developer Console**.

## 7.2 Run the code and watch it fail

Opened **Debug → Open Execute Anonymous Window**, ticked **Open Log**, and ran:

```apex
List<Candidate__c> people = new List<Candidate__c>{
 new Candidate__c(Name = 'Rahul Verma', Email__c = 'rahul@example.com',
 Total_Experience__c = 2),
 new Candidate__c(Name = 'Anita Das', Email__c = 'anita@example.com',
 Total_Experience__c = 4),
 new Candidate__c(Name = 'Kiran Kumar', Email__c = 'kiran@example.com',
 Total_Experience__c = -1)
};
insert people;
```

| Line | What it does |
|---|---|
| `List<Candidate__c> people = new List<Candidate__c>{ ... };` | Builds a list of three candidates in memory. Nothing is saved yet. |
| `Total_Experience__c = -1` | Kiran's bad value, which my validation rule blocks. |
| `insert people;` | Tries to save all three in one all-or-none statement. |

**It failed**, with this error:
```text
System.DmlException: Insert failed. First exception on row 2; first error:
FIELD_CUSTOM_VALIDATION_EXCEPTION, Experience cannot be negative.: [Total_Experience__c]
```

<img width="755" height="636" alt="Screenshot 2026-12-18 185905" src="https://github.com/user-attachments/assets/20300cd2-0613-4a65-a3ff-250245aaddfc" />

**Was anyone added?** No. The Candidates tab had none of the three. A plain `insert` on a list is **all-or-none**, so Kiran's bad row (row 2, counting from 0) caused the whole batch, including the two valid candidates, to be rolled back.

## 7.3 Fix the code

Replaced `insert people;` with a partial save that reports bad rows, then applies the good ones to the job. Cleared the window and ran the full code:

```apex
List<Candidate__c> people = new List<Candidate__c>{
 new Candidate__c(Name = 'Rahul Verma', Email__c = 'rahul@example.com',
 Total_Experience__c = 2),
 new Candidate__c(Name = 'Anita Das', Email__c = 'anita@example.com',
 Total_Experience__c = 4),
 new Candidate__c(Name = 'Kiran Kumar', Email__c = 'kiran@example.com',
 Total_Experience__c = -1)
};

Database.SaveResult[] results = Database.insert(people, false);
for (Integer i = 0; i < results.size(); i++) {
 if (!results[i].isSuccess()) {
 System.debug(people[i].Name + ': ' + results[i].getErrors()[0].getMessage());
 }
}

Job_Opening__c job = [SELECT Id FROM Job_Opening__c
 WHERE Name = 'Salesforce Developer' LIMIT 1];
List<Application__c> apps = new List<Application__c>();
for (Candidate__c c : people) {
 if (c.Id != null) {
 apps.add(new Application__c(Job_Opening__c = job.Id, Candidate__c = c.Id));
 }
}
insert apps;
System.debug(apps.size() + ' applications created');
```

### How the code works

| Code | What it does |
|---|---|
| `Database.SaveResult[] results = Database.insert(people, false);` | Saves the list with partial success. `false` means don't roll everything back if one record fails. |
| `for (Integer i = 0; i < results.size(); i++)` | Loops through the results, one per candidate, in the same order. |
| `if (!results[i].isSuccess())` | Picks out the records that failed. |
| `System.debug(people[i].Name + ': ' + results[i].getErrors()[0].getMessage());` | Logs the candidate's name and the reason it failed. |
| `Job_Opening__c job = [SELECT Id ... LIMIT 1];` | Finds the Salesforce Developer job. |
| `List<Application__c> apps = new List<Application__c>();` | Prepares an empty list for the new applications. |
| `if (c.Id != null)` | Only saved candidates have an Id, so failed ones are skipped. |
| `apps.add(new Application__c(Job_Opening__c = job.Id, Candidate__c = c.Id));` | Builds an application linking the job and the candidate. |
| `insert apps;` | Saves all the applications in one statement. |
| `System.debug(apps.size() + ' applications created');` | Logs how many were created. |

## 7.4 Check and fix the data

### The debug log
With **Debug Only** ticked, the log shows Kiran reported and two applications created:

```text
Kiran Kumar: Experience cannot be negative.
2 applications created
```

<img width="748" height="655" alt="Screenshot 2026-12-18 190722" src="https://github.com/user-attachments/assets/0c15251d-ef30-44c2-bd6f-5d0aa858b627" />

### Fix Kiran by hand
Kiran's real experience is 1 year. I added him manually in the Candidates tab with the correct value. The same could be done in code:

```apex
insert new Candidate__c(Name = 'Kiran Kumar', Email__c = 'kiran@example.com',
 Total_Experience__c = 1);
```

The list now has six candidates: Kiran Kumar, Anita Das, Rahul Verma, Arjun Reddy, Sneha Rao and Priya Sharma.

<img width="1118" height="602" alt="Screenshot 2026-12-18 190745" src="https://github.com/user-attachments/assets/7402e3dd-7c45-49e0-8556-f2372aa3abd5" />

### Applicant Count
**Salesforce Developer** now shows **Applicant Count 3**: Priya from Day 3, plus Rahul and Anita from today.

<img width="1118" height="600" alt="Screenshot 2026-12-18 190817" src="https://github.com/user-attachments/assets/25320924-da44-4272-a6f4-f05a7ec11a36" />

### Double-check with SOQL (optional)
These can be run in the **Query Editor** tab of the Developer Console:

```sql
SELECT Name, Email__c, Total_Experience__c FROM Candidate__c ORDER BY CreatedDate DESC
```
```sql
SELECT Name, Applicant_Count__c FROM Job_Opening__c
```

---

## What I built
- Loaded candidates with **Apex** in the Developer Console
- Watched a plain insert fail on one bad record (-1 years of experience)
- Fixed it with a **partial save** that reports the bad rows
- Created applications for the good records, then added the bad one by hand

## Biggest learning
Partial success lets good data in while bad data is reported, not lost.

---

## Bonus challenge: incident note for TalentBridge

**What failed:** Loading three candidates with a plain insert failed because one row (Kiran Kumar) had -1 years of experience, which our validation rule blocks.

**Why nothing was saved:** A standard insert is all-or-none, so one bad row rolled back the entire batch, including the two valid candidates.

**What I changed:** I switched to a partial save with `Database.insert(list, false)`, logged the bad row, created applications for the two saved candidates, and added Kiran manually with the corrected value of 1 year.

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| Apex | Salesforce's programming language |
| Execute Anonymous | Runs Apex without saving it |
| DML | insert, update, upsert, delete, undelete |
| All-or-none | One failure rolls back everything |
| `Database.insert(list, false)` | Partial success |
| SaveResult | One result per record |
| `System.debug()` | Writes a value to the log |
| Debug Only | Shows just the debug lines |

## Interview questions

**Q1. What is the difference between `insert` and `Database.insert`?**

A plain `insert` on a list is all-or-none, so one failure rolls back everything. `Database.insert(list, false)` allows partial success, so good records save and failures are reported in the results.

**Q2. What happened to the valid candidates when one row failed?**

Nothing was saved, because the DML was all-or-none and the failure rolled back the whole batch.

**Q3. How do you find which rows failed in a partial save?**

Loop over the `SaveResult` array, check `isSuccess()`, and read `getErrors()[0].getMessage()` for the failures.

**Q4. How did you create applications only for saved candidates?**

Saved records get an Id, so I checked `c.Id != null` before creating each application.

**Q5. How do you view only your debug output?**

Tick Debug Only in the Developer Console's log view.

# Day 10: The Client Sends the Sheet Again

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Project:** TalentBridge Recruitment App
**Day 10 of 30 · Week 2: Core Apex**

## Goal of the day
Handle a candidate list from a job fair, where some people are new and some already exist with old details. The client brief: *"We send you candidate lists from job fairs. Some people are new, some you already have with old details."* Inserting would create duplicates, and updating would miss the new people. **Upsert** does both, matched on email.

---

# Part 1: Concepts I learned

## 1. DML statements

| Statement | What it does |
|---|---|
| `insert` | Creates new records |
| `update` | Changes existing records |
| `upsert` | Updates a record if it matches, otherwise creates it |
| `delete` | Moves records to the Recycle Bin |
| `undelete` | Restores records from the Recycle Bin |

## 2. What is an External ID?
An External ID is a field marked as an identifier from an outside system. Upsert can use it to decide whether a record already exists. I made **Email** an External ID on Candidate.

## 3. How upsert decides

| Situation | What happens |
|---|---|
| One record has that email | It is **updated** |
| No record has that email | A new record is **created** |
| More than one record has that email | It **fails** with `DUPLICATE_EXTERNAL_ID` |

That is why upsert needs each email to match at most one record, and why Priya S was deleted on Day 8.

## 4. `Database.upsert`
`Database.upsert(list, Candidate__c.Email__c, false)` upserts a list, matching on the Email field. The `false` allows partial success. It returns one `UpsertResult` per record.

| Method | Meaning |
|---|---|
| `isSuccess()` | True if the record saved |
| `isCreated()` | True if a new record was created, false if an existing one was updated |
| `getErrors()` | The errors, if it failed |

## 5. Bulk update pattern
One query, one loop and one `update` statement. The loop only changes values in memory, and a single `update` saves them all.

## 6. The Recycle Bin and `ALL ROWS`
A deleted record goes to the Recycle Bin. A normal query skips deleted records, so to find one I add `IsDeleted = true` and end the query with `ALL ROWS`.

## 7. Important navigation paths

| Task | Navigation |
|---|---|
| Make a field an External ID | Object Manager → Candidate → Fields & Relationships → Email → Edit → External ID |
| Run Apex | Developer Console → Debug → Open Execute Anonymous Window |
| See deleted records | App Launcher → Recycle Bin |

---

# Part 2: Practical steps

## 10.1 Make Email an external ID

1. Went to **Object Manager → Candidate → Fields & Relationships → Email → Edit**.
2. Ticked **External ID**.
3. Left **Unique** unticked.
4. Saved.

The field shows **External ID** ticked, with the API name `Email__c`:

<img width="1119" height="599" alt="Screenshot 2026-12-21 165144" src="https://github.com/user-attachments/assets/ee58907b-d4d8-4872-9773-164776fb881a" />


## 10.2 Upsert the sheet

Ran in the **Execute Anonymous Window** with **Open Log** ticked:

```apex
List<Candidate__c> sheet = new List<Candidate__c>{
 new Candidate__c(Name = 'Rahul Verma', Email__c = 'rahul@example.com',
 Total_Experience__c = 2.5),
 new Candidate__c(Name = 'Meena Iyer', Email__c = 'meena@example.com',
 Total_Experience__c = 5)
};
Database.UpsertResult[] results = Database.upsert(sheet, Candidate__c.Email__c, false);
for (Integer i = 0; i < results.size(); i++) {
 String outcome = !results[i].isSuccess()
 ? 'FAILED: ' + results[i].getErrors()[0].getMessage()
 : (results[i].isCreated() ? 'created' : 'updated');
 System.debug(sheet[i].Name + ' -> ' + outcome);
}
```

| Code | What it does |
|---|---|
| `List<Candidate__c> sheet = ...` | The client's sheet: Rahul (existing, now 2.5 years) and Meena (new). |
| `Database.upsert(sheet, Candidate__c.Email__c, false)` | Upserts the list, matching on Email, with partial success. |
| `results[i].isSuccess()` | Checks whether each row saved. |
| `results[i].isCreated() ? 'created' : 'updated'` | Reports whether a record was created or updated. |
| `System.debug(sheet[i].Name + ' -> ' + outcome)` | Logs the result for each person. |

**Result:**
```text
Rahul Verma -> updated
Meena Iyer -> created
```

Rahul's experience changed from 2 to 2.5, and Meena was created.

<img width="1118" height="662" alt="Screenshot 2026-12-21 170325" src="https://github.com/user-attachments/assets/b857954c-eef1-4a10-8c55-d3afcdc2e444" />

## 10.3 Update, delete, undelete

### Bulk update
Moved every Applied application for QA Engineer to Screening, with one query, one loop and one update:

```apex
List<Application__c> apps = [SELECT Id, Stage__c FROM Application__c
 WHERE Job_Opening__r.Name = 'QA Engineer' AND Stage__c = 'Applied'];
for (Application__c a : apps) {
 a.Stage__c = 'Screening';
}
update apps;
System.debug(apps.size() + ' applications moved to Screening');
```

**Result:** `2 applications moved to Screening`

<img width="1119" height="665" alt="Screenshot 2026-12-21 170417" src="https://github.com/user-attachments/assets/c49cc5e8-3687-4a53-8610-9cdb8aec1cb5" />

### Delete Meena
```apex
Candidate__c meena = [SELECT Id FROM Candidate__c
 WHERE Email__c = 'meena@example.com' LIMIT 1];
delete meena;
```

Meena then appears in the **Recycle Bin**, deleted on 12/21/2026 at 5:05 PM, along with Priya S from Day 8:

<img width="1118" height="600" alt="Screenshot 2026-12-21 170654" src="https://github.com/user-attachments/assets/9c75021c-f72e-4926-8306-a0b531a702e2" />

### Undelete Meena
```apex
Candidate__c gone = [SELECT Id, Name FROM Candidate__c
 WHERE Email__c = 'meena@example.com' AND IsDeleted = true
 LIMIT 1 ALL ROWS];
undelete gone;
System.debug(gone.Name + ' restored');
```

| Code | What it does |
|---|---|
| `AND IsDeleted = true` | Selects only deleted records. |
| `LIMIT 1 ALL ROWS` | `ALL ROWS` includes deleted records in the query. |
| `undelete gone;` | Restores the record from the Recycle Bin. |

**Result:** `Meena Iyer restored`

<img width="1118" height="664" alt="Screenshot 2026-12-21 170822" src="https://github.com/user-attachments/assets/6314b2ad-2528-4bcc-a5bb-f7bb4a2016c4" />

---

## What I built
- Made **Email** an External ID on Candidate
- An **upsert** that updated one candidate and created another in one command
- A **bulk update** moving two QA Engineer applications to Screening
- **Delete and undelete** in Apex, using `ALL ROWS` to find a deleted record

## Biggest learning
Upsert matches on an external ID, so one command updates what exists and creates what doesn't.

---

## Bonus challenge: upsert with a duplicate email

Recreated **Priya S** with the same email as Priya Sharma, then ran an upsert for Priya:

```apex
Database.UpsertResult r = Database.upsert(
 new Candidate__c(Name = 'Priya Sharma', Email__c = 'priya.sharma@example.com'),
 Candidate__c.Email__c, false);
System.debug(r.isSuccess() + ' ' + r.getErrors());
```

**Error:**
```text
false (Database.Error[getFields=(Email__c);getMessage=Email: more than one record
found for external id field: [a01bm00003UfzKrAAJ, a01bm00003TJV2fAAH];
getStatusCode=DUPLICATE_EXTERNAL_ID;])
```

**Why:** two candidates (Priya Sharma and Priya S) now share that email, so Salesforce can't tell which one to update and refuses to guess. The two record IDs in the message are the two matching records.

<img width="1118" height="665" alt="Screenshot 2026-12-21 172112" src="https://github.com/user-attachments/assets/ac56486f-b8df-4e2d-8f2b-9bdfbb37dbd8" />

Deleted **Priya S** again afterwards, so each email matches only one record.

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| Upsert | Update if it matches, otherwise create |
| External ID | A field used to match records |
| `isCreated()` | True for new records, false for updates |
| `DUPLICATE_EXTERNAL_ID` | More than one record has the same external ID |
| Bulk update | One query, one loop, one `update` |
| `delete` / `undelete` | Move to and restore from the Recycle Bin |
| `ALL ROWS` | Includes deleted records in a query |

## Interview questions

**Q1. What is upsert and when do you use it?**

Upsert updates a record if it already exists and creates it if it doesn't, in one statement. I use it for repeated imports from a client, matched on an external ID such as email.

**Q2. What is an external ID?**

A field marked as an identifier, used to match incoming records to existing ones during upsert.

**Q3. What happens if two records share the same external ID value?**

The upsert fails with `DUPLICATE_EXTERNAL_ID`, because Salesforce can't tell which record to update.

**Q4. How do you find out whether upsert created or updated a record?**

With `UpsertResult.isCreated()`, which is true for a new record and false for an updated one.

**Q5. How do you query deleted records?**

Add `IsDeleted = true` and end the query with `ALL ROWS`, then restore with `undelete`.

**Q6. How do you update many records without hitting limits?**

Query once, change the records in a loop, and use a single `update` on the list.

# Day 12: Your First Trigger

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Project:** TalentBridge Recruitment App
**Day 12 of 30 · Week 2: Core Apex**

## Goal of the day
The client brief: *"One: a candidate must not apply twice for the same job. Two: when we hire someone, close the job automatically."*

Validation rules can only see the record being saved, so I wrote an **Apex trigger** with the logic in a **handler class**, bulk-safe from the start.

---

# Part 1: Concepts I learned

## 1. Why a trigger and not a validation rule
Both rules depend on **other records**: the existing applications for the duplicate check, and the Job Opening for closing the job. A validation rule can't query other records or change them, but a trigger can.

## 2. Trigger basics

| Term | Meaning |
|---|---|
| Trigger | Apex code that runs automatically when a record is inserted, updated, deleted or undeleted |
| `before` trigger | Runs before the record is saved. Used to check, change or block the record. |
| `after` trigger | Runs after the record is saved. Used to change other records. |
| `Trigger.new` | The list of new or changed records |
| `Trigger.oldMap` | A Map of Id to the record as it was **before** the update |
| `Trigger.isBefore`, `isAfter`, `isInsert`, `isUpdate` | Flags telling me which event is running |
| `addError('text')` | Stops that record from saving and shows my message |

## 3. Why these two events

| Rule | Event | Why |
|---|---|---|
| Block duplicates | `before insert` | Stop the record before it is created |
| Close the job | `after update` | The application is already saved as Hired, and now I change a different record |

## 4. The handler pattern

| Rule | Why |
|---|---|
| One trigger per object | The order of several triggers on one object is not guaranteed |
| Trigger only calls a handler | The logic is easier to read, reuse and test |
| Bulk-safe | One query and one DML for any number of records (the Day 11 lesson) |

## 5. Important navigation paths

| Task | Navigation |
|---|---|
| Create a class | Developer Console → File → New → Apex Class |
| Create a trigger | Developer Console → File → New → Apex Trigger |
| Backup way to create a trigger | Object Manager → Application → Triggers → New |

---

# Part 2: Practical steps

## 12.1 The handler class

Created the class first, because the trigger calls it and won't compile without it.

**Developer Console → File → New → Apex Class → `ApplicationTriggerHandler`**

```apex
public with sharing class ApplicationTriggerHandler {
    public static void blockDuplicates(List<Application__c> incoming) {
        Set<Id> candidateIds = new Set<Id>();
        for (Application__c a : incoming) {
            candidateIds.add(a.Candidate__c);
        }
        Set<String> taken = new Set<String>();
        for (Application__c a : [SELECT Candidate__c, Job_Opening__c FROM Application__c
                                 WHERE Candidate__c IN :candidateIds]) {
            taken.add(a.Candidate__c + '|' + a.Job_Opening__c);
        }
        for (Application__c a : incoming) {
            String key = a.Candidate__c + '|' + a.Job_Opening__c;
            if (taken.contains(key)) {
                a.addError('This candidate has already applied for this job.');
            }
            taken.add(key); // also catches two copies in the same batch
        }
    }

    public static void closeFilledJobs(List<Application__c> updated,
                                       Map<Id, Application__c> oldMap) {
        Set<Id> jobIds = new Set<Id>();
        for (Application__c a : updated) {
            if (a.Stage__c == 'Hired' && oldMap.get(a.Id).Stage__c != 'Hired') {
                jobIds.add(a.Job_Opening__c);
            }
        }
        if (jobIds.isEmpty()) {
            return;
        }
        List<Job_Opening__c> jobs = new List<Job_Opening__c>();
        for (Id jobId : jobIds) {
            jobs.add(new Job_Opening__c(Id = jobId, Status__c = 'Closed'));
        }
        update jobs;
    }
}
```

### `blockDuplicates`

| Code | What it does |
|---|---|
| `blockDuplicates(List<Application__c> incoming)` | Receives all the new applications in one list. |
| First loop, `candidateIds.add(...)` | Collects the candidate Ids being saved. A Set ignores repeats. |
| `SELECT ... WHERE Candidate__c IN :candidateIds` | **One query** for all existing applications of those candidates. |
| `taken.add(candidate + '\|' + job)` | Builds a key from candidate plus job. That pair identifies a duplicate. |
| `taken.contains(key)` | True if the new application repeats an existing pair. |
| `a.addError(...)` | Blocks only that record and shows my message. |
| `taken.add(key)` | Adds the new key, so a duplicate inside the same batch is caught too. |

### `closeFilledJobs`

| Code | What it does |
|---|---|
| `a.Stage__c == 'Hired' && oldMap.get(a.Id).Stage__c != 'Hired'` | True only when the stage has just **changed to** Hired. |
| `jobIds.add(a.Job_Opening__c)` | Collects each job once, even if two people are hired for it. |
| `if (jobIds.isEmpty()) return;` | Nothing to close, so no DML. |
| `new Job_Opening__c(Id = jobId, Status__c = 'Closed')` | A record carrying only the Id and the one field to change. |
| `update jobs;` | **One DML statement** for all the jobs. |

## 12.2 The trigger

**Developer Console → File → New → Apex Trigger → `ApplicationTrigger` on `Application__c`**

```apex
trigger ApplicationTrigger on Application__c (before insert, after update) {
    if (Trigger.isBefore && Trigger.isInsert) {
        ApplicationTriggerHandler.blockDuplicates(Trigger.new);
    }
    if (Trigger.isAfter && Trigger.isUpdate) {
        ApplicationTriggerHandler.closeFilledJobs(Trigger.new, Trigger.oldMap);
    }
}
```

| Part | Meaning |
|---|---|
| `before insert, after update` | The two events the trigger listens to. |
| `Trigger.isBefore && Trigger.isInsert` | Runs the duplicate check only on a new record. |
| `Trigger.isAfter && Trigger.isUpdate` | Runs the job-closing check only after an update. |
| Only calls, no logic | One trigger per object, with all logic in the handler. |

## 12.3 Test it in the app

### Test 1: a duplicate application is blocked
Created a second Application for **Arjun Reddy** on **QA Engineer**, a job he had already applied for, and clicked Save.

**Result:** the save was blocked with the message *This candidate has already applied for this job.* and no record was created.

<img width="1118" height="601" alt="Screenshot 2026-12-23 115452" src="https://github.com/user-attachments/assets/80dbb884-a71d-4990-93ae-1c85bee36c44" />

### Test 2: hiring closes the job
Moved **Priya Sharma's** Salesforce Developer application (APP-0001) to **Hired**:

<img width="1118" height="597" alt="Screenshot 2026-12-23 115812" src="https://github.com/user-attachments/assets/7673c1a9-79e7-4a1b-9be2-010599f81aed" />

Then opened the **Salesforce Developer** job. Its Status changed to **Closed**, which I did not edit myself. Its Last Modified time (12/23/2026, 11:56 AM) matches the application's.

<img width="1119" height="601" alt="Screenshot 2026-12-23 115750" src="https://github.com/user-attachments/assets/ed6823a2-fadf-4c26-8555-a9b0925c1373" />

---

## What I built
- A **before insert** trigger that blocks duplicate applications for the same candidate and job
- An **after update** trigger that closes a job when an application changes to Hired
- A **handler class** that does all the work with **one query and one DML**, so it is bulk-safe

## Biggest learning
Validation rules only see one record. Rules that depend on other records need a trigger, and the trigger should only call a handler.

---

## Bonus challenge

**Why does the trigger hold no logic itself, only calls to the handler?**
It keeps one trigger per object, and the logic in a class is easier to read, reuse and test.

**Why does `closeFilledJobs` compare with `oldMap`?**
So the job closes only when the stage changes to Hired, not every time an already-hired application is saved, which would keep re-closing a job someone reopened.

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| Trigger | Apex that runs automatically on record events |
| `before` / `after` | Before: check or block. After: change other records. |
| `Trigger.new` / `Trigger.oldMap` | New records / old values (update only) |
| `addError` | Blocks that record with a message |
| Handler class | Holds the logic, and the trigger just calls it |
| One trigger per object | Keeps the order predictable |
| `oldMap` comparison | Reacts only to a real change |

## Interview questions

**Q1. When do you use a trigger instead of a validation rule?**

When the rule depends on other records, or needs to change other records. A validation rule can only see the record being saved.

**Q2. What is the difference between before and after triggers?**

A before trigger runs before the record is saved, so it can check, change or block it. An after trigger runs once the record is saved and its Id exists, which suits changing other records.

**Q3. What is the handler pattern and why use it?**

The trigger only calls a handler class that holds the logic. It gives one trigger per object, and the logic is reusable and testable.

**Q4. How do you stop a record from saving in a trigger?**

Call `addError('message')` on the record in a before trigger.

**Q5. Why compare `Trigger.new` with `Trigger.oldMap`?**

To run logic only when a field has really changed, for example when the stage changes to Hired.

**Q6. How did you make the trigger bulk-safe?**

I collected the Ids first, ran one query, used a Set for lookups and ran a single `update`, with no SOQL or DML inside a loop.

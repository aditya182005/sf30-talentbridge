# Day 21: Break-Fix Lab, The Job That Never Ran

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Project:** TalentBridge Recruitment App
**Day 21 of 30 · Week 3: Real-World Apex**

## Goal of the day
The incident: *over the weekend an admin "cleaned up" the Recruiting Setting and left Stale After Days empty. On Monday nothing was flagged and nobody saw an error.*

Background jobs fail quietly. I reproduced the failure, found the real cause without guessing, fixed it, and made sure the next failure is noticed.

---

# Part 1: Concepts I learned

## 1. Where to look when a scheduled job didn't run

| Step | Where | Question it answers |
|---|---|---|
| 1 | Setup → Scheduled Jobs | Is the job still scheduled? When is its next run? |
| 2 | Setup → Apex Jobs | Did it run? Is the Status Completed or Failed? Any Failures? |
| 3 | The error (Status Detail, or a debug log) | What exactly went wrong, and on which line? |
| 4 | The data or setting behind it | Why did that happen? |

## 2. Key terms

| Term | Meaning |
|---|---|
| Silent failure | A background job that fails with nobody watching |
| `AsyncApexJob` | The object behind the Apex Jobs page: Status, NumberOfErrors, ExtendedStatus |
| `context.getJobId()` | The Id of the batch job that is running now |
| `?.` (safe navigation) | `s?.Field__c` returns null instead of crashing when `s` is null |
| `??` (null-coalescing) | `a ?? b` means "use `a`, or `b` if `a` is null" |
| Read-only metadata record | A Custom Metadata record from `getInstance` can't be changed in Apex, so I build a new one |

## 3. Where a batch can fail, and who catches it

| Method | Fails when... | Does `finish` run? |
|---|---|---|
| `start` | The query can't be built (today's incident) | No, the job fails before anything starts |
| `execute` | One chunk fails | Yes, the job shows Completed but Failures is above 0 |

A **Completed** job is not proof of success. The Failures column must be checked too.

## 4. Important navigation paths

| Task | Navigation |
|---|---|
| See what is scheduled | Setup → Scheduled Jobs |
| See what ran and failed | Setup → Apex Jobs |
| Change the setting | Setup → Custom Metadata Types → Recruiting Setting → Manage Records → Default → Edit |
| Make a field optional | Recruiting Setting → Custom Fields → Stale After Days → Edit → untick Required |

---

# Part 2: Practical steps

## 21.1 Reproduce

### Step 1: make the setting empty
Stale After Days was marked Required, so first I unticked **Required** on that field, then cleared its value on the Default record. Max Active Applications stayed at **2**.

<img width="1119" height="598" alt="Screenshot 2027-01-01 135418" src="https://github.com/user-attachments/assets/d5a9dee5-06ca-4b20-88d1-2e89a1473def" />

### Step 2: run the batch by hand

```apex
Id jobId = Database.executeBatch(new StaleApplicationBatch(), 200);
System.debug('Batch job ' + jobId);
```

The code itself succeeds, because the failure happens later in the background.

### Step 3: find the error
**Setup → Apex Jobs** shows the newest Batch Apex row:

| Column | Value |
|---|---|
| Submitted Date | 1/1/2027, 1:52 PM |
| Job Type | Batch Apex |
| Status | **Failed** |
| Status Detail | `First error: Attempt to de-reference a null object` |
| Total Batches | 0 |
| Failures | 1 |
| Apex Class | StaleApplicationBatch |

The page also shows that the nightly job **did run and Completed** at 2:00 AM on 12/31/2026 and 1/1/2027, before I emptied the setting. The error detail names no line.

<img width="1119" height="601" alt="Screenshot 2027-01-01 135624" src="https://github.com/user-attachments/assets/fba79f18-b32a-459f-82df-71db70df616a" />

### Step 4: which line in `start` meets the empty value?
Line 5 of `start`:

```apex
Integer days = RecruitingSettings.current().Stale_After_Days__c.intValue();
```

| Part | What happens |
|---|---|
| `RecruitingSettings.current()` | Finds the Default record, so the record exists |
| `.Stale_After_Days__c` | The field is empty, so the value is `null` |
| `.intValue()` | Calling a method on `null` throws the NullPointerException |

The old `current()` only handled a **missing record**, not a record with an **empty value**. Because the job failed in `start`, no chunk was ever processed, which is why Total Batches is 0 and `finish` never ran.

## 21.2 Fix the cause

### Step 1: remove the schedule first
Salesforce won't save a scheduled class, or any class it uses, while the job is scheduled. In **Setup → Scheduled Jobs** I deleted **Nightly stale check**. The old schedule now shows as **Aborted** on the Apex Jobs page.

### Step 2: change `current()`

```apex
public with sharing class RecruitingSettings {
    @TestVisible private static Recruiting_Setting__mdt cached;
    public static Recruiting_Setting__mdt current() {
        if (cached == null) {
            Recruiting_Setting__mdt s = Recruiting_Setting__mdt.getInstance('Default');
            cached = new Recruiting_Setting__mdt(
                Max_Active_Applications__c = s?.Max_Active_Applications__c ?? 3,
                Stale_After_Days__c = s?.Stale_After_Days__c ?? 14);
        }
        return cached;
    }
}
```

| Code | What it does |
|---|---|
| `getInstance('Default')` | Reads the Default record, which may be missing, or present with empty fields. |
| `s?.Max_Active_Applications__c` | The value, or `null` if the record is missing, with no crash. |
| `?? 3` | If that value is empty, use 3. |
| `s?.Stale_After_Days__c ?? 14` | The same for the stale days, with 14 as the safe default. |
| `new Recruiting_Setting__mdt(...)` | Builds a new record, because records from `getInstance` are read-only ("Record is read-only"). |
| `return cached;` | Returns a setting that never has an empty number. |

This replaces the two `if (cached == null)` blocks from Day 17. The one expression covers "record missing" and "value empty". It also protects `limitActiveApplications`, which reads `Max_Active_Applications__c`.

### Step 3: run the batch again
The same Execute Anonymous code now finishes without an error. The new row on the Apex Jobs page (1/1/2027, 4:12 PM) shows Status **Completed**, Total Batches 0 and Failures 0. Zero batches is correct, because no application is older than the safe default of 14 days.

<img width="1119" height="603" alt="Screenshot 2027-01-01 162130" src="https://github.com/user-attachments/assets/a26ce2de-3c26-424f-8d7a-f9a01f324dab" />

## 21.3 Notice failures next time

```apex
public void finish(Database.BatchableContext context) {
    AsyncApexJob job = [SELECT Status, NumberOfErrors, ExtendedStatus
                        FROM AsyncApexJob WHERE Id = :context.getJobId()];
    if (job.NumberOfErrors > 0) {
        insert new Error_Log__c(Source__c = 'StaleApplicationBatch', Severity__c = 'ERROR',
            Message__c = job.NumberOfErrors + ' failed batch(es): ' + job.ExtendedStatus);
    }
}
```

| Code | What it does |
|---|---|
| `context.getJobId()` | The Id of the batch that is finishing. |
| `SELECT Status, NumberOfErrors, ExtendedStatus FROM AsyncApexJob` | Reads the job's own result. |
| `job.NumberOfErrors > 0` | At least one chunk failed. |
| `insert new Error_Log__c(...)` | Writes a record to the Error Log from Day 16. |
| `job.NumberOfErrors + ' failed batch(es): ' + job.ExtendedStatus` | The message: how many failed and the first error text. |

`finish` only runs if `start` succeeds. It catches failed **chunks**, and the safe `current()` from step 21.2 protects `start`.

<img width="1118" height="622" alt="Screenshot 2027-01-01 162342" src="https://github.com/user-attachments/assets/bf97b07d-7b45-48be-bbdc-7d7196ed148c" />

### Schedule it again

```apex
System.schedule('Nightly stale check', '0 0 2 * * ?', new StaleApplicationBatch());
```

**Setup → Scheduled Jobs** shows **Nightly stale check** again, submitted 1/1/2027 at 4:24 PM, with the next run on **1/2/2027 at 2:00 AM**, type Scheduled Apex.

<img width="1118" height="599" alt="Screenshot 2027-01-01 162505" src="https://github.com/user-attachments/assets/289b98b7-d011-4c56-b766-9214e99bb154" />

---

## What I built
- A reproduction of the incident: an empty setting made the nightly batch **Fail** in `start`
- A diagnosis from **Scheduled Jobs, Apex Jobs and the code line** instead of guessing
- A safe `current()` with `?.` and `??` that never returns an empty number
- A `finish` method that writes an **Error Log** record when a batch has failures
- The nightly job **scheduled again** for 2 AM

## Biggest learning
Background jobs fail quietly, so every one needs a safe default and a way to tell someone when it fails.

---

## Bonus challenge

**The incident note for TalentBridge, in 3 lines:**

```text
What failed: The nightly StaleApplicationBatch crashed in start because an admin cleared Stale After Days, and RecruitingSettings passed an empty number to the code, which caused a null reference error.
Why nobody noticed: Background jobs fail silently, and nothing checked the Apex Jobs page or logged the failure.
The two changes: current() now treats an empty value like a missing record and falls back to a safe default, and finish writes an Error Log record whenever a batch has failed chunks.
```

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| Where to look | Scheduled Jobs, Apex Jobs, the error, then the data or setting |
| Failed job | Status Detail shows the error, and the debug log shows the line |
| Completed job | Check the Failures column, because Completed isn't the same as success |
| `start` fails | `finish` never runs |
| `execute` fails | The job shows Completed, Failures above 0, and `finish` runs |
| `?.` and `??` | Null-safe access and a default value |
| Metadata record | Read-only, so build a new one |
| `AsyncApexJob` | `NumberOfErrors` and `ExtendedStatus` tell what failed |
| Scheduled class | Delete the schedule before saving the class or any class it uses |

## Interview questions

**Q1. A scheduled job didn't run. What do you check?**

In order: Scheduled Jobs (is it still scheduled, and when is the next run), Apex Jobs (did it run, and what is the status and failure count), the error in Status Detail or the debug log, and then the data or setting behind it.

**Q2. Why do background jobs fail silently?**

They run without a user on screen, so no red error is shown. Someone must look at the Apex Jobs page, or the code must log or send its own alert.

**Q3. How do you find which line failed in a batch?**

Status Detail usually gives only the message. I open the debug log for the Batch Apex run and search for `FATAL_ERROR`, which shows the class, method and line, such as `StaleApplicationBatch.start: line 5`.

**Q4. What caused the NullPointerException here?**

An admin cleared the Stale After Days value. The record still existed, so `getInstance` returned it, but `Stale_After_Days__c` was null and `.intValue()` on null throws the error.

**Q5. How do you make code safe against empty settings?**

Use `?.` and `??` to fall back to a default, as in `s?.Stale_After_Days__c ?? 14`. Because metadata records are read-only, I build a new record with the safe values.

**Q6. Why did you have to delete the scheduled job before saving the class?**

Salesforce won't save a scheduled class, or a class it uses, while the job is scheduled. I deleted the schedule, saved the fix and then scheduled the job again.

**Q7. Does `finish` run when `start` fails?**

No. The job fails before any batch starts. `finish` runs when `start` succeeds, even if some chunks fail, so the safe `current()` protects `start` and the `finish` logging catches failed chunks.

**Q8. Why is "Completed" not proof that a batch worked?**

A batch where a chunk fails still ends as Completed, with Failures above 0. I check the Failures column, or query `AsyncApexJob.NumberOfErrors` in `finish`.

# Day 19: The Night Shift

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Project:** TalentBridge Recruitment App
**Day 19 of 30 · Week 3: Real-World Apex**

## Goal of the day
The client brief: *"Applications sit for weeks with nobody touching them. Flag the ones nobody has updated recently, every night, before we come in."*

That can mean thousands of records, more than one transaction can handle. I built an **Is Stale** flag, a **Batch Apex** class that processes the records in chunks, and a **schedule** that starts it at 2 AM every night. The "how many days is stale" number comes from the Day 17 Custom Metadata setting, so the client can change it without code.

---

# Part 1: Concepts I learned

## 1. Batch Apex

| Term | Meaning |
|---|---|
| Batch Apex | Processes a large set of records in chunks (200 by default). Each chunk is its own transaction with fresh limits. |
| `Database.Batchable<SObject>` | The interface a batch class implements |
| `start(...)` | Runs once. Returns the query that picks all the records to process. |
| `execute(..., List<...> scope)` | Runs once per chunk. `scope` holds that chunk's records. |
| `finish(...)` | Runs once at the end |
| `Database.QueryLocator` | A query that can return up to 50 million records |
| `Database.executeBatch(job, size)` | Starts the batch and returns a job Id. The second number is the chunk size. |

## 2. Scheduled Apex

| Term | Meaning |
|---|---|
| Schedulable | A class with `execute(SchedulableContext)` that Salesforce can start on a timetable |
| Cron expression | The timetable text, such as `0 0 2 * * ?` |
| `System.schedule(name, cron, job)` | Registers the schedule and returns a job Id |
| Scheduled Jobs page | Setup page that lists the schedule and its next run time |

## 3. Queueable vs Batch

| | Queueable (Day 18) | Batch (today) |
|---|---|---|
| Use when | A follow-up task for a known, smallish set of records | More records than one transaction can handle, or a job that runs regularly |
| Size | One transaction | Up to 50 million records, in chunks |
| Starts from | A trigger or any Apex | Any Apex, or a schedule |

## 4. Important navigation paths

| Task | Navigation |
|---|---|
| Add a field | Setup → Object Manager → Application → Fields & Relationships → New |
| Change the setting | Setup → Custom Metadata Types → Recruiting Setting → Manage Records → Default → Edit |
| Create a class | Developer Console → File → New → Apex Class |
| See the schedule | Setup → Scheduled Jobs |

---

# Part 2: Practical steps

## 19.1 The Is Stale flag

Added a field to **Application**:

| Setting | Value |
|---|---|
| Field Label | Is Stale |
| API name | `Is_Stale__c` |
| Type | Checkbox |

The Fields & Relationships page shows it next to Candidate, Job Opening, Meets Experience and Stage:

<img width="1118" height="599" alt="Screenshot 2026-12-30 131552" src="https://github.com/user-attachments/assets/ea13d35f-7bd6-4f2d-a42b-f87ab7efa4e8" />

## 19.2 One class, batch and schedule

```apex
public with sharing class StaleApplicationBatch
        implements Database.Batchable<SObject>, Schedulable {

    public Database.QueryLocator start(Database.BatchableContext context) {
        Integer days = RecruitingSettings.current().Stale_After_Days__c.intValue();
        Datetime cutoff = Datetime.now().addDays(-days);
        return Database.getQueryLocator([
            SELECT Id FROM Application__c
            WHERE Stage__c NOT IN ('Hired', 'Rejected')
            AND Is_Stale__c = false AND LastModifiedDate <= :cutoff]);
    }

    public void execute(Database.BatchableContext context, List<Application__c> scope) {
        for (Application__c a : scope) {
            a.Is_Stale__c = true;
        }
        update scope;
    }

    public void finish(Database.BatchableContext context) {
        System.debug('Stale application check finished');
    }

    public void execute(SchedulableContext context) {
        Database.executeBatch(new StaleApplicationBatch(), 200);
    }
}
```

| Code | What it does |
|---|---|
| `implements Database.Batchable<SObject>, Schedulable` | One class that is both a batch job and something that can be scheduled. |
| `RecruitingSettings.current().Stale_After_Days__c.intValue()` | Reads the Day 17 setting, so the client controls the number of days. |
| `Datetime.now().addDays(-days)` | The cutoff: "now minus 14 days" for the default setting. |
| `Database.getQueryLocator([...])` | Returns the query that picks all records to process, up to 50 million. |
| `Stage__c NOT IN ('Hired', 'Rejected')` | Only active applications can go stale. |
| `Is_Stale__c = false` | Skips ones already flagged, so each is flagged once. |
| `LastModifiedDate <= :cutoff` | Not touched since the cutoff. |
| `execute(Database.BatchableContext, List<Application__c> scope)` | Runs once per chunk of up to 200 records, as its own transaction. |
| `a.Is_Stale__c = true` | Flags each record in the chunk. |
| `update scope;` | One update per chunk. The query selected only the Id, so these are clean records (the Day 13 lesson). |
| `finish(...)` | Runs at the end. Here it only writes a debug line. |
| `execute(SchedulableContext context)` | The method Salesforce calls at the scheduled time. |
| `Database.executeBatch(new StaleApplicationBatch(), 200)` | Starts the batch with chunks of 200. |

The two `execute` methods have different parameters, so Apex treats them as different methods.

<img width="1118" height="618" alt="Screenshot 2026-12-30 125130" src="https://github.com/user-attachments/assets/ef06fe83-c32e-47c2-bd22-0bbc98f4754d" />

## 19.3 Run it now

### Step 1: make the records count as stale
My applications are new, so none is 14 days old. For the test only, I edited the Default setting and set **Stale After Days = 0**. The cutoff then becomes "now", so every active application qualifies.

<img width="1118" height="598" alt="Screenshot 2026-12-30 125412" src="https://github.com/user-attachments/assets/34d21b2b-97a8-4953-827a-cb16812771de" />

### Step 2: run the batch

```apex
Id jobId = Database.executeBatch(new StaleApplicationBatch(), 200);
System.debug('Batch job ' + jobId);
```

**Result:**
```text
DEBUG|Batch job 707bm00001jTNkCAAW
```

The code finished at once, and the Logs tab shows **Batch Apex** entries with Status **Success** for the background run.

<img width="1119" height="626" alt="Screenshot 2026-12-30 125900" src="https://github.com/user-attachments/assets/b2ec179f-91ce-4a17-92c2-bfd954cc50b9" />

### Step 3: check the flags
The Applications list (156 items), sorted by Is Stale, shows the ticked checkbox on the active applications (APP-0156, APP-0005, APP-0004, APP-0003, APP-0002). The Hired Load Test applications are not touched, because the query skips Hired and Rejected.

<img width="1118" height="380" alt="Screenshot 2026-12-30 130545" src="https://github.com/user-attachments/assets/26bd411d-a93b-4683-a6eb-274de799a0a7" />

### Step 4: put the setting back
I set **Stale After Days back to 14**. Leaving it at 0 would flag everything every night.

<img width="1119" height="602" alt="Screenshot 2026-12-30 130702" src="https://github.com/user-attachments/assets/c838ad87-6b2c-4865-966a-cfebe7edf609" />

## 19.4 Schedule it for 2 AM

```apex
System.schedule('Nightly stale check', '0 0 2 * * ?', new StaleApplicationBatch());
```

| Part | Meaning |
|---|---|
| `'Nightly stale check'` | The job's name, which must be unique |
| `'0 0 2 * * ?'` | Second 0, minute 0, hour 2, every day, every month, no specific weekday: 2:00 AM every day |
| `new StaleApplicationBatch()` | The Schedulable class to run |

**Setup → Scheduled Jobs** now shows:

| Column | Value |
|---|---|
| Job Name | Nightly stale check |
| Submitted By | KOKALA, ADITYA |
| Submitted | 12/30/2026, 1:12 PM |
| Next Scheduled Run | **12/31/2026, 2:00 AM** |
| Type | Scheduled Apex |

<img width="1118" height="599" alt="Screenshot 2026-12-30 131552" src="https://github.com/user-attachments/assets/41082285-56e9-419b-a312-7ca0c8f2d27e" />

---

## What I built
- An **Is Stale** checkbox on Application
- A **`StaleApplicationBatch`** class that is both Batch Apex and Schedulable
- A batch that reads "stale after days" from the Day 17 Custom Metadata setting
- A **Nightly stale check** schedule that runs at 2 AM every day

## Biggest learning
Batch Apex handles more records than one transaction can, and Scheduled Apex makes the work run by itself.

---

## Bonus challenge

**Read the cron expression `0 0 2 * * ?` field by field.**

A cron expression is a string of fields, read from left to right: Seconds, Minutes, Hours, Day of month, Month, Day of week, and an optional Year.

| Field | Value | Meaning |
|---|---|---|
| Seconds | `0` | at second 0 |
| Minutes | `0` | at minute 0 |
| Hours | `2` | at 2 AM (24-hour clock) |
| Day of month | `*` | every day of the month |
| Month | `*` | every month |
| Day of week | `?` | no specific weekday |

Together: **2:00:00 AM, every day.**

The `?` means "no specific value". Day of month and Day of week both choose the day, so they can't both be set. One of them must be `?`.

**Every weekday at 7 AM:**

```text
0 0 7 ? * MON-FRI
```

| Field | Value | Meaning |
|---|---|---|
| Seconds | `0` | at second 0 |
| Minutes | `0` | at minute 0 |
| Hours | `7` | at 7 AM |
| Day of month | `?` | no specific day of the month |
| Month | `*` | every month |
| Day of week | `MON-FRI` | Monday to Friday |

The hour changes to `7`, and the day is now chosen by Day of week, so Day of month becomes `?`. The numeric form `0 0 7 ? * 2-6` also works, because Sunday is 1. The expression `0 0 7 * * MON-FRI` is invalid, because it has `*` in Day of month and a value in Day of week.

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| Batch Apex | `start`, `execute` (once per chunk) and `finish` |
| `Database.getQueryLocator` | Picks up to 50 million records |
| Chunk size | 200 by default, set in `Database.executeBatch(job, size)` |
| Schedulable | `execute(SchedulableContext)` starts the batch |
| Cron | Seconds Minutes Hours Day-of-month Month Day-of-week |
| `?` | Needed in one of the two day fields |
| `0 0 2 * * ?` | 2:00 AM every day |
| `0 0 7 ? * MON-FRI` | 7:00 AM on weekdays |
| `Is_Stale__c = false` | Each record is flagged only once |
| Setting back to 14 | Otherwise everything is flagged every night |

## Interview questions

**Q1. When do you use Batch Apex?**

When there are more records than one transaction can handle, or a job must run regularly. A batch can process up to 50 million records, 200 per chunk by default, and each chunk is its own transaction with fresh limits.

**Q2. What are the three methods of a batch class?**

`start` runs once and returns the query that picks the records. `execute` runs once per chunk with that chunk's records. `finish` runs once at the end, for a summary, an email or starting another job.

**Q3. What is a `QueryLocator` and why use it?**

`Database.getQueryLocator` returns the query for a batch. It can return up to 50 million records, while a normal SOQL query returns at most 50,000 rows in a transaction.

**Q4. What is the difference between Queueable and Batch?**

Queueable is for a follow-up task on a known, smallish set of records, in one transaction. Batch is for large volumes, processed in chunks, or for work that runs regularly.

**Q5. How do you schedule Apex, and what does the cron expression `0 0 2 * * ?` mean?**

The class implements `Schedulable`, and `System.schedule(name, cron, job)` registers it. The expression means second 0, minute 0, hour 2, every day, every month, no specific weekday: 2:00 AM every day.

**Q6. Why is there a `?` in a cron expression?**

Day of month and Day of week both choose the day, so they can't both be set. `?` means "no specific value", and one of the two fields must use it.

**Q7. How do you write a cron expression for every weekday at 7 AM?**

`0 0 7 ? * MON-FRI`. The hour is 7, Day of month is `?`, Month is `*`, and Day of week is `MON-FRI`.

**Q8. Why does the query include `Is_Stale__c = false`?**

So each application is flagged only once. Flagging also updates its Last Modified date, and without the check the batch would re-process the same records every night.

**Q9. Why read the number of days from Custom Metadata?**

So the client can change "stale after" from 14 to any number in Setup, with no code change and no deployment (Day 17).

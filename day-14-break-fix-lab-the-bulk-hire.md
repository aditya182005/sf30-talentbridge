# Day 14: Break-Fix Lab: The Bulk Hire

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Project:** TalentBridge Recruitment App
**Day 14 of 30 · Week 2: Core Apex**

## Goal of the day
A teammate "simplified" my hiring code. It worked when they hired one person, but when TalentBridge marked all 150 load-test applications as Hired in one go, Salesforce threw an error. My job: **reproduce** it, find the **root cause**, **fix** it, and add a **regression test** so it never comes back.

---

# Part 1: Concepts I learned

## 1. The break-fix order

| Step | Meaning |
|---|---|
| Reproduce | Make the bug happen on purpose, and copy the exact error |
| Root cause | Find the real reason, not just the error message |
| Fix | Change the code to remove the cause |
| Regression test | A test that fails if the bug ever returns |

## 2. Key terms

| Term | Meaning |
|---|---|
| Regression | Something that used to work breaks after a change |
| Bulk path | The code path that runs when many records change at once |
| Governor limit | A per-transaction cap, here 100 SOQL queries and 150 DML statements |

## 3. Why a quick test passes and real use fails
The limits count **statements**, not records. A query inside a loop costs 1 for one record but 150 for 150 records. Code that is fine for one hire breaks once the loop passes 100.

## 4. Coverage is not bulk safety
A test can run every line of code and still miss a bug, because it only ran them with one record. Every trigger path needs a test with many records.

## 5. Important navigation paths

| Task | Navigation |
|---|---|
| Edit the handler | Developer Console → File → Open → Apex Class → ApplicationTriggerHandler |
| Run Apex | Debug → Open Execute Anonymous Window |
| Run tests | Test → New Run → ApplicationTriggerTest → Run |

---

# Part 2: Practical steps

## 14.1 The teammate's change

Replaced the body of `closeFilledJobs` in `ApplicationTriggerHandler` with the "simplified" version:

```apex
public static void closeFilledJobs(List<Application__c> updated,
                                   Map<Id, Application__c> oldMap) {
    for (Application__c a : updated) {
        if (a.Stage__c == 'Hired') {
            Job_Opening__c job = [SELECT Id FROM Job_Opening__c WHERE Id = :a.Job_Opening__c];
            job.Status__c = 'Closed';
            update job;
        }
    }
}
```

It looks shorter and simpler, but there is a query and an update inside the loop.

## 14.2 Reproduce the incident

Ran this in the **Execute Anonymous Window** to hire all 150 Load Test applications in one update:

```apex
List<Application__c> apps = [SELECT Id FROM Application__c
                             WHERE Candidate__r.Name LIKE 'Load Test%'];
for (Application__c a : apps) {
    a.Stage__c = 'Hired';
}
update apps;
```

| Code | What it does |
|---|---|
| `WHERE Candidate__r.Name LIKE 'Load Test%'` | Finds the 150 applications whose candidate is named Load Test. |
| `a.Stage__c = 'Hired'` | Marks each one Hired in memory. |
| `update apps;` | Saves all 150 in one update, so the trigger runs once for all of them. |

**Error:**
```text
Line: 24, Column: 1
System.LimitException: Too many SOQL queries: 101
```

Line 24 is the query inside the loop in the handler. The whole transaction was rolled back, so no data changed.

<img width="1119" height="667" alt="Screenshot 2026-12-25 190239" src="https://github.com/user-attachments/assets/4300089d-68b3-4ab4-8bd9-8ae126be8a9f" />

### Do the Day 13 tests catch it?
Ran `ApplicationTriggerTest` with the teammate's code still in place. **All 3 tests passed**, and the handler even showed 100% coverage (19/19).

<img width="1119" height="664" alt="Screenshot 2026-12-25 190811" src="https://github.com/user-attachments/assets/f06bdf49-a05b-4ae1-b287-ae614ffd8518" />

**Why they didn't catch it:**

| Test | Why it missed the bug |
|---|---|
| `hiringClosesTheJob` | Hires **one** application, so the bad code runs 1 query and 1 DML. That is within limits. |
| `handles200ApplicationsAtOnce` | Tests **inserts** (the duplicate check), not the hiring update. |
| `blocksASecondApplicationForTheSameJob` | Tests the duplicate rule only. |

Coverage was 100%, yet the bulk case was never tested.

## 14.3 Name the problems

| # | Problem | Why it breaks |
|---|---|---|
| 1 | **SOQL inside the loop** | One query per application. The 101st query fails. |
| 2 | **DML inside the loop** (`update job;`) | One DML statement per application. After fixing problem 1, the 151st DML would fail with `Too many DML statements`. |

A third weakness: the new code also dropped the **`oldMap` check**, so any save of an already-hired application would close the job again.

The error showed only the first limit hit, so the second problem was hidden behind it.

## 14.4 Fix it

Put my Day 12 version back:

```apex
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
```

| Why it is bulk-safe | |
|---|---|
| `Set<Id> jobIds` | Collects each job once, however many people were hired. |
| No query | `new Job_Opening__c(Id = jobId, ...)` needs no SOQL. |
| One `update jobs;` | One DML for all the jobs. |
| `oldMap` check | Reacts only to a real change to Hired. |

## 14.5 Add the regression test

Added to `ApplicationTriggerTest`:

```apex
@IsTest
static void hiring150AtOnceClosesTheJob() {
    Job_Opening__c job = [SELECT Id FROM Job_Opening__c LIMIT 1];
    List<Candidate__c> people = new List<Candidate__c>();
    for (Integer i = 0; i < 150; i++) {
        people.add(new Candidate__c(Name = 'Hire ' + i,
                   Email__c = 'hire' + i + '@example.com', Total_Experience__c = 1));
    }
    insert people;
    List<Application__c> apps = new List<Application__c>();
    for (Candidate__c c : people) {
        apps.add(new Application__c(Job_Opening__c = job.Id, Candidate__c = c.Id));
    }
    insert apps;

    List<Application__c> changes = new List<Application__c>();
    for (Application__c a : apps) {
        changes.add(new Application__c(Id = a.Id, Stage__c = 'Hired'));
    }
    Test.startTest();
    update changes;
    Test.stopTest();

    Job_Opening__c result = [SELECT Status__c FROM Job_Opening__c WHERE Id = :job.Id];
    Assert.areEqual('Closed', result.Status__c);
}
```

| Code | What it does |
|---|---|
| First two loops, `insert people` and `insert apps` | Builds 150 candidates and 150 applications on one job. Each application needs its own candidate because of the duplicate rule. |
| `changes.add(new Application__c(Id = a.Id, Stage__c = 'Hired'))` | Clean records with only the Id and Stage (the Day 13 lesson). |
| `Test.startTest(); update changes; Test.stopTest();` | Hires all 150 in **one update**, and only this part is measured against the limits. |
| `Assert.areEqual('Closed', result.Status__c)` | The job must be Closed afterwards. |

**Result:** all **4 tests pass**. `hiring150AtOnceClosesTheJob` ran in 2 seconds. Coverage: `ApplicationTrigger` 100% (4/4), `ApplicationTriggerHandler` 95% (23/24), overall 60%.

<img width="1118" height="665" alt="Screenshot 2026-12-25 192407" src="https://github.com/user-attachments/assets/a928cd10-e538-4f58-b785-d19e7205a02e" />

## 14.6 Run the bulk update again

Ran the same script from 14.2, with one extra line to show the limits it used:

```apex
List<Application__c> apps = [SELECT Id FROM Application__c
                             WHERE Candidate__r.Name LIKE 'Load Test%'];
for (Application__c a : apps) {
    a.Stage__c = 'Hired';
}
update apps;
System.debug('Queries: ' + Limits.getQueries() + ', DML: ' + Limits.getDmlStatements());
```

**Result:** it succeeded, and the log shows:
```text
Queries: 1, DML: 2
```

That is 1 query (finding the applications) and 2 DML statements (the applications and the single job update), for 150 records.

<img width="1118" height="664" alt="Screenshot 2026-12-25 192519" src="https://github.com/user-attachments/assets/c94dfee7-297e-45e0-b546-d39c8d153c38" />

The **Bulk Test Job** now shows Status **Closed**, with Applicant Count 150, last modified 12/25/2026 at 7:23 PM:

<img width="1118" height="601" alt="Screenshot 2026-12-25 192628" src="https://github.com/user-attachments/assets/362f85c0-5e31-4828-89d9-3255dd64bf00" />

---

## What I built
- **Reproduced** the incident: `Too many SOQL queries: 101` when hiring 150 at once
- Found **two root causes**: SOQL and DML inside a loop
- **Restored** the bulk-safe handler
- Added the regression test **`hiring150AtOnceClosesTheJob`**

## Biggest learning
Coverage doesn't mean bulk-safe. Every trigger path needs a test with many records.

---

## Bonus challenge: the incident note

```text
What failed: Hiring 150 applications in one update failed with "System.LimitException: Too many SOQL queries: 101".
Root cause: A refactor of closeFilledJobs ran a SOQL query and an update inside a loop, which works for one record but breaks past 100.
Prevention: The new test hiring150AtOnceClosesTheJob hires 150 applications in one update, so this fails in testing before it reaches production.
```

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| Break-fix order | Reproduce, root cause, fix, regression test |
| Limits count statements | A query in a loop costs one per record |
| 100 / 150 | SOQL queries / DML statements per transaction |
| Bulk-safe pattern | Collect Ids in a Set, build records, one DML |
| Regression test | Fails if the bug returns |
| Coverage | Doesn't mean the bulk path is tested |
| `Limits.getQueries()` | Shows queries used |

## Interview questions

**Q1. Tell me about a production bug you fixed.**

Hiring 150 applications at once failed with "Too many SOQL queries: 101". I reproduced it with a script, found the root cause (a query and an update inside a loop after a refactor), restored the bulk-safe version and added a 150-record test so it can't come back.

**Q2. Why did the existing tests pass with the broken code?**

They only hired one record, and the bulk test covered inserts, not the hiring update. Code coverage was 100%, but the bulk path was never tested.

**Q3. What is a regression test?**

A test written to catch one specific bug, so it fails if the bug ever returns.

**Q4. What were the two problems in the teammate's code?**

A SOQL query inside the loop and a DML statement inside the loop. Each costs one limit unit per record.

**Q5. How do you make this kind of code bulk-safe?**

Collect the Ids in a Set, build the records in the loop, and run one DML. Don't query at all when the Id is enough.

**Q6. How do you know how many limits your code used?**

`Limits.getQueries()` and `Limits.getDmlStatements()`. Mine showed 1 query and 2 DML for 150 records.

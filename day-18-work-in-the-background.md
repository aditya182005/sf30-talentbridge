# Day 18: Work in the Background

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Project:** TalentBridge Recruitment App
**Day 18 of 30 · Week 3: Real-World Apex**

## Goal of the day
The client brief: *"Give every candidate a profile score so recruiters call the most complete profiles first."*

Scoring may later call other systems and take time, so it shouldn't run while the recruiter waits for Save. I built a **Profile Score** field, a **Queueable job** that calculates it, and a **trigger** that queues the job for every new candidate.

---

# Part 1: Concepts I learned

## 1. Synchronous vs asynchronous

| Term | Meaning |
|---|---|
| Synchronous | Runs now, while the user waits. A trigger normally works this way. |
| Asynchronous | Runs later in the background, so the user doesn't wait. |

## 2. Queueable Apex

| Term | Meaning |
|---|---|
| Queueable | A class that `implements Queueable` and runs in the background |
| `execute(QueueableContext context)` | The method that runs in the background |
| `System.enqueueJob(...)` | Puts the job in the queue and returns a job Id |
| Constructor parameters | How data (here, a `Set<Id>`) is passed into the job |
| Apex Jobs page | Setup page where a job goes from Queued to Processing to Completed |
| Chaining | A job starting another job from its own `execute` |

## 3. Why Queueable and not `@future`

| | `@future` | Queueable |
|---|---|---|
| Parameters | Simple types only | **Objects and collections** |
| Returns a job Id to monitor | No | **Yes** |
| Can chain | No | **Yes** |

## 4. How the score works

Each of four checks adds 25 points, so a complete profile scores 100:

| Check | Points |
|---|---|
| Has an email | 25 |
| Has a phone | 25 |
| Has experience above 0 | 25 |
| Has at least one application | 25 |

## 5. Important navigation paths

| Task | Navigation |
|---|---|
| Add a field | Setup → Object Manager → Candidate → Fields & Relationships → New |
| Create a class | Developer Console → File → New → Apex Class |
| Create a trigger | Developer Console → File → New → Apex Trigger |
| Watch the job | Setup → Apex Jobs |

---

# Part 2: Practical steps

## 18.1 The Profile Score field

Added a field to **Candidate**:

| Setting | Value |
|---|---|
| Field Label | Profile Score |
| API name | `Profile_Score__c` |
| Type | Number(3, 0) |

The Fields & Relationships page shows it next to Email, Phone and Total Experience:

<img width="1119" height="602" alt="Screenshot 2026-12-29 120416 - Copy" src="https://github.com/user-attachments/assets/85f1cb2b-c938-433a-8faa-6f022f14fd98" />

## 18.2 The scoring job

```apex
public with sharing class CandidateScoringJob implements Queueable {
    private final Set<Id> candidateIds;

    public CandidateScoringJob(Set<Id> candidateIds) {
        this.candidateIds = candidateIds;
    }

    public void execute(QueueableContext context) {
        List<Candidate__c> people = [SELECT Id, Email__c, Phone__c, Total_Experience__c,
                                     (SELECT Id FROM Applications__r LIMIT 1)
                                     FROM Candidate__c WHERE Id IN :candidateIds];
        for (Candidate__c c : people) {
            Integer score = 0;
            if (String.isNotBlank(c.Email__c)) {
                score += 25;
            }
            if (String.isNotBlank(c.Phone__c)) {
                score += 25;
            }
            if (c.Total_Experience__c != null && c.Total_Experience__c > 0) {
                score += 25;
            }
            if (!c.Applications__r.isEmpty()) {
                score += 25;
            }
            c.Profile_Score__c = score;
        }
        update people;
    }
}
```

| Code | What it does |
|---|---|
| `implements Queueable` | Makes the class a background job. It must have an `execute` method. |
| `private final Set<Id> candidateIds` | Holds the candidates this job must score. |
| Constructor `CandidateScoringJob(Set<Id> candidateIds)` | Receives the Ids when the job is created and stores them. |
| `execute(QueueableContext context)` | Runs later, in the background. |
| `WHERE Id IN :candidateIds` | Reads all the candidates in one query. |
| `(SELECT Id FROM Applications__r LIMIT 1)` | Subquery: only needs to know whether the candidate has at least one application. |
| `String.isNotBlank(...)` | True when the field has a value, not null and not empty. |
| `score += 25` | Adds 25 points for each check that passes. |
| `c.Applications__r.isEmpty()` | True when the candidate has no applications. |
| `update people;` | One update for all candidates, so it is bulk-safe. |

<img width="1119" height="665" alt="Screenshot 2026-12-29 120656 - Copy" src="https://github.com/user-attachments/assets/02ae0bf3-5529-4b5e-8685-b25eca7ac9d0" />

## 18.3 Run it by hand

```apex
Set<Id> everyone = new Map<Id, Candidate__c>([SELECT Id FROM Candidate__c]).keySet();
Id jobId = System.enqueueJob(new CandidateScoringJob(everyone));
System.debug('Queued job ' + jobId);
```

| Code | What it does |
|---|---|
| `new Map<Id, Candidate__c>([SELECT Id FROM Candidate__c])` | Builds a Map of every candidate, keyed by Id. |
| `.keySet()` | Takes just the Ids as a `Set<Id>`. |
| `new CandidateScoringJob(everyone)` | Creates the job and hands it the Ids. |
| `System.enqueueJob(...)` | Puts it in the queue and returns the job Id. |

**Result:**
```text
DEBUG|Queued job 707bm00001jBqpY
```

The code finished at once, and the Logs tab shows a second entry, **QueueableHandler**, for the job itself.

<img width="1119" height="664" alt="Screenshot 2026-12-29 120806" src="https://github.com/user-attachments/assets/f61fb87e-fa99-4d11-aacc-ba10470f079e" />

**Setup → Apex Jobs:** the same job Id `707bm00001jBqpY` shows Job Type **Queueable**, Apex Class **CandidateScoringJob** and Status **Completed**.

<img width="1119" height="602" alt="Screenshot 2026-12-29 120932" src="https://github.com/user-attachments/assets/d34e8b64-5d90-4613-81b7-0c728e0aec8b" />

**The scores:** the Candidates list (158 items), sorted by Profile Score, now shows a score of **75** for the Load Test candidates.

<img width="1118" height="601" alt="Screenshot 2026-12-29 121324" src="https://github.com/user-attachments/assets/276deb6d-aa36-4790-b17d-d8e4d3c216a2" />

## 18.4 Score new candidates automatically

```apex
trigger CandidateTrigger on Candidate__c (after insert) {
    System.enqueueJob(new CandidateScoringJob(Trigger.newMap.keySet()));
}
```

| Code | What it does |
|---|---|
| `after insert` | Runs once the candidate exists and has an Id. |
| `Trigger.newMap.keySet()` | The Ids of all the candidates just saved. |
| `System.enqueueJob(...)` | Starts one background job for the whole batch, not one per record. |

<img width="1118" height="622" alt="Screenshot 2026-12-29 121607" src="https://github.com/user-attachments/assets/415922f2-3298-485e-9cf1-fd293640d736" />

## 18.5 Test it with a new candidate

Created a candidate **Aditya** with an email, a phone and 1.0 years of experience, and no application. The save was instant. A few minutes later the record showed:

**Result:**
```text
Profile Score = 75
```

Email, phone and experience give 75, and there's no application yet. The record was created at 12:22 PM and last modified at 12:29 PM, which is when the job wrote the score.

<img width="1118" height="597" alt="Screenshot 2026-12-29 122959" src="https://github.com/user-attachments/assets/c03f7eab-f089-48e6-b8eb-c071dd3536b4" />

---

## What I built
- A **Profile Score** field on Candidate
- A **`CandidateScoringJob`** Queueable that scores 25 points each for email, phone, experience and applications
- A **`CandidateTrigger`** that queues the job after every insert, so Save stays instant
- A job I started by hand and watched go to Completed on the Apex Jobs page

## Biggest learning
Slow or repeatable work belongs in a Queueable job, so the user never waits for it.

---

## Bonus challenge

**Why does the trigger run only after insert, not after update?**
The job's own `update people;` would fire an after update trigger, which would queue the job again, which would update again. The score would keep re-queuing itself.

**What would happen if the job's own update fired the trigger again?**
An endless chain of jobs. Salesforce limits how deep a chain can go, so it would end in errors, and every candidate would be re-saved over and over for no reason.

**Write a test that proves the score, enqueuing between `Test.startTest()` and `Test.stopTest()`.**

```apex
@IsTest
private class CandidateScoringTest {
    @IsTest
    static void newCandidateGetsScoredInTheBackground() {
        Candidate__c cand = new Candidate__c(
            Name = 'Scored Person', Email__c = 'scored@example.com',
            Phone__c = '9999999999', Total_Experience__c = 3);

        Test.startTest();
        insert cand;        // the trigger queues the job
        Test.stopTest();    // the job runs here

        Candidate__c result = [SELECT Profile_Score__c FROM Candidate__c WHERE Id = :cand.Id];
        Assert.areEqual(75, result.Profile_Score__c);
    }

    @IsTest
    static void emptyProfileScoresZero() {
        Candidate__c cand = new Candidate__c(Name = 'Empty Person');

        Test.startTest();
        insert cand;
        Test.stopTest();

        Candidate__c result = [SELECT Profile_Score__c FROM Candidate__c WHERE Id = :cand.Id];
        Assert.areEqual(0, result.Profile_Score__c);
    }
}
```

| Code | What it does |
|---|---|
| `@IsTest private class` | Marks the class as a test, so it doesn't count against the org's code size. |
| `new Candidate__c(Name = ..., Email__c = ..., ...)` | A candidate with email, phone and experience, and no application. |
| `Test.startTest()` | Starts a fresh set of limits and begins collecting background jobs. |
| `insert cand;` | Fires `CandidateTrigger`, which queues the job. |
| `Test.stopTest()` | Runs the queued job to completion before the next line. |
| Query after `stopTest()` | Reads the score the job wrote. |
| `Assert.areEqual(75, ...)` | Email + phone + experience = 75, with no application yet. |
| Second test: `Name = 'Empty Person'` | Nothing to score, so the result is 0. |

Without `Test.startTest()` and `Test.stopTest()`, the job never runs in a test, and the score would stay empty.

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| Queueable | `implements Queueable` with an `execute` method |
| `System.enqueueJob(job)` | Queues the job and returns a job Id |
| Constructor | Passes the data into the job |
| Apex Jobs | Setup page to watch Queued → Processing → Completed |
| Queueable vs `@future` | Queueable takes objects, returns a job Id and can chain |
| `after insert` | The record has an Id, and the job's update doesn't re-fire the trigger |
| One job per batch | Pass the whole `Set<Id>`, not one job per record |
| Test | Enqueue between `Test.startTest()` and `Test.stopTest()` |

## Interview questions

**Q1. What is Queueable Apex and when do you use it?**

A class that implements `Queueable` and runs in the background. I use it for work the user shouldn't wait for, such as slow processing or calling other systems. In TalentBridge it scores every new candidate after Save.

**Q2. Future or Queueable?**

Queueable. It accepts objects and collections as parameters, returns a job Id I can monitor, and can chain to another job. `@future` takes only simple types, returns nothing and can't chain.

**Q3. How do you pass data into a Queueable job?**

Through the constructor. My job takes a `Set<Id>` and stores it in a private variable that `execute` uses later.

**Q4. How do you start and monitor a Queueable job?**

`System.enqueueJob(new MyJob(data))` starts it and returns a job Id. In Setup → Apex Jobs I can see the same Id go from Queued to Processing to Completed, with Status Detail if it fails.

**Q5. Why is the trigger after insert and not after update?**

The job's own update would fire the trigger again, which would queue the job again, in an endless loop. After insert runs once per new record, and the record already has an Id by then.

**Q6. Why queue one job for the whole batch instead of one per record?**

A transaction can queue only a limited number of jobs. One job with the whole Id set uses one queue slot, and the job reads all candidates in one query and updates them in one DML.

**Q7. How do you test a Queueable job?**

I enqueue it, or insert a record that fires the trigger, between `Test.startTest()` and `Test.stopTest()`. `stopTest()` runs the job to completion, and then I query the record and assert the score.

# Day 11: Hitting the Limits

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Project:** TalentBridge Recruitment App
**Day 11 of 30 · Week 2: Core Apex**

## Goal of the day
Load 150 candidates and 150 applications using only **3 DML statements**, then break the SOQL limit on purpose with a query inside a loop, and fix it with bulkified code.

---

# Part 1: Concepts I learned

## 1. Governor limits
Salesforce runs many customers on shared servers (multitenancy). To stop one piece of code from using all the resources, every transaction has limits. When code goes over a limit, Salesforce stops it with a `System.LimitException`.

| Limit (per synchronous transaction) | Value |
|---|---|
| SOQL queries | 100 |
| DML statements | 150 |
| Rows changed by DML | 10,000 |
| Rows returned by SOQL | 50,000 |

A `LimitException` can't be caught with try/catch, and the whole transaction is rolled back.

## 2. Why code written like a beginner's breaks
The limits count **statements**, not records. One query that returns 150 rows costs 1. A query inside a loop that runs 150 times costs 150.

| Pattern | Cost for 150 records |
|---|---|
| SOQL inside a loop | 150 queries (fails at 101) |
| DML inside a loop | 150 DML statements |
| One query, then a loop | 1 query |
| Loop that builds a list, then one `insert` | 1 DML statement |

## 3. Bulkification
Writing code that handles many records at once:
1. **Never put SOQL or DML inside a loop.**
2. Collect records in a List or Set, then run one query or one DML.
3. Use a relationship query or a Map to look up related data in memory.

## 4. The `Limits` class
It reports how much of a limit has been used.

| Method | Returns |
|---|---|
| `Limits.getQueries()` | SOQL queries used so far |
| `Limits.getLimitQueries()` | The SOQL query limit (100) |
| `Limits.getDmlStatements()` | DML statements used so far |

## 5. Two ways to avoid a query in a loop

| Way | How it works | Queries |
|---|---|---|
| Relationship query | Read the parent field in the same query, e.g. `Candidate__r.Total_Experience__c` | 1 |
| Set + Map | Collect the Ids in a Set, query once into a Map, then look up in the loop | 2 |

---

# Part 2: Practical steps

## 11.1 Load 150 candidates and applications

First created a job for the test, **Bulk Test Job** for the client **Orbit Fintech**, then ran this in the **Execute Anonymous Window**. It uses only 3 DML statements:

```apex
Account client = [SELECT Id FROM Account WHERE Name = 'Orbit Fintech' LIMIT 1];
Job_Opening__c job = new Job_Opening__c(
 Name = 'Bulk Test Job', Client__c = client.Id,
 Status__c = 'Open', Min_Experience__c = 0);
insert job;

List<Candidate__c> people = new List<Candidate__c>();
for (Integer i = 1; i <= 150; i++) {
 people.add(new Candidate__c(
 Name = 'Load Test ' + i,
 Email__c = 'load' + i + '@example.com',
 Total_Experience__c = Math.mod(i, 8)));
}
insert people;

List<Application__c> apps = new List<Application__c>();
for (Candidate__c c : people) {
 apps.add(new Application__c(Job_Opening__c = job.Id, Candidate__c = c.Id));
}
insert apps;
System.debug('DML statements used: ' + Limits.getDmlStatements());
```

| Code | What it does |
|---|---|
| `insert job;` | DML statement 1: the job. |
| `for (...) { people.add(...) }` | Builds 150 candidates in memory. No DML inside the loop. |
| `insert people;` | DML statement 2: all 150 candidates at once. |
| `apps.add(new Application__c(...))` | Builds one application per candidate, using the Ids that `insert` filled in. |
| `insert apps;` | DML statement 3: all 150 applications at once. |

**Result:** the job record shows **Applicant Count = 150**, calculated by the Roll-Up Summary from Day 3.

<img width="1119" height="602" alt="Screenshot 2026-12-22 115055" src="https://github.com/user-attachments/assets/343d3ea4-c3cc-42aa-8232-7edcc9c45249" />

The Candidates list now holds Load Test 1 to Load Test 150:

<img width="1119" height="601" alt="Screenshot 2026-12-22 115414" src="https://github.com/user-attachments/assets/4f8c5511-cdc7-4a81-8021-1c205aea4c23" />

## 11.2 Break it on purpose

Ran code that looks reasonable but runs a SOQL query inside the loop:

```apex
List<Application__c> apps = [SELECT Candidate__c FROM Application__c];
for (Application__c a : apps) {
 Candidate__c c = [SELECT Total_Experience__c FROM Candidate__c WHERE Id = :a.Candidate__c];
 System.debug(c.Total_Experience__c);
}
```

**Error:**
```text
Execute Anonymous Error
Line: 2, Column: 1
System.LimitException: Too many SOQL queries: 101
```

**Why:** the first query uses 1. The loop then runs a new query for every application, so on the 100th pass the total reaches 101 and Salesforce stops the code. There are 150 applications, so it could never finish.

<img width="1119" height="664" alt="Screenshot 2026-12-22 115546" src="https://github.com/user-attachments/assets/513e310c-3f1c-423c-9485-2fdee1ea251e" />

## 11.3 Fix 1: a relationship query

Read the candidate's experience through the application in the same query, so the loop needs no query at all:

```apex
List<Application__c> apps = [SELECT Candidate__r.Total_Experience__c FROM Application__c];
for (Application__c a : apps) { System.debug(a.Candidate__r.Total_Experience__c); }

System.debug('Queries used: ' + Limits.getQueries() + ' of ' + Limits.getLimitQueries());
```

| Code | What it does |
|---|---|
| `Candidate__r.Total_Experience__c` | Goes from the application up to its candidate (child to parent) in a single query. |
| `a.Candidate__r.Total_Experience__c` | Reads that value from memory inside the loop. No query. |
| `Limits.getQueries()` | Shows how many queries were used. |

**Result:** 150 experience values were logged (0.0 to 7.0, repeating), and the last line reads:
```text
Queries used: 1 of 100
```

<img width="1118" height="664" alt="Screenshot 2026-12-22 120002" src="https://github.com/user-attachments/assets/dc338426-f73c-492b-a418-a7a360f2a6c8" />

---

## What I built
- A **Bulk Test Job** with **150 candidates and 150 applications**, loaded with 3 DML statements
- A deliberate **SOQL-in-a-loop** failure: `Too many SOQL queries: 101`
- A **bulkified fix** using a relationship query, down from 101+ queries to 1

## Biggest learning
Limits count statements, not records. The same job costs 1 query or 100+ queries, depending only on whether the query sits inside a loop.

---

## Bonus challenge: the Set + Map fix

Fixed it a second way, without a relationship query:

```apex
List<Application__c> apps = [SELECT Candidate__c FROM Application__c];
Set<Id> ids = new Set<Id>();
for (Application__c a : apps) {
 ids.add(a.Candidate__c);
}
Map<Id, Candidate__c> people = new Map<Id, Candidate__c>(
 [SELECT Total_Experience__c FROM Candidate__c WHERE Id IN :ids]);
for (Application__c a : apps) {
 System.debug(people.get(a.Candidate__c).Total_Experience__c);
}
System.debug('Queries used: ' + Limits.getQueries());
```

| Code | What it does |
|---|---|
| `List<Application__c> apps = [...]` | Query 1: all the applications. |
| `ids.add(a.Candidate__c)` | Collects each candidate Id in a Set, which ignores repeats. |
| `new Map<Id, Candidate__c>([... WHERE Id IN :ids])` | Query 2: gets all the candidates at once and stores them by Id. |
| `people.get(a.Candidate__c)` | Looks up the candidate in memory. No query. |

**Result:**
```text
Queries used: 2
```

Two queries, however many records there are.

<img width="1119" height="664" alt="Screenshot 2026-12-22 122740" src="https://github.com/user-attachments/assets/ccc2366e-94cf-4424-bf34-a14771e4cfa6" />

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| Governor limits | Per-transaction caps because the platform is shared |
| 100 / 150 | SOQL queries / DML statements per transaction |
| `LimitException` | Can't be caught, and the transaction rolls back |
| Bulkify | No SOQL or DML in loops |
| Relationship query | Reads parent fields in one query |
| Set + Map | 2 queries: collect Ids, then look up in memory |
| `Limits.getQueries()` | Shows queries used |

## Interview questions

**Q1. What are governor limits and why do they exist?**

They are per-transaction caps on queries, DML, CPU and memory. They exist because many customers share the same servers, so one customer's code can't use all the resources.

**Q2. What happens when code exceeds a governor limit?**

Salesforce throws a `System.LimitException`, which can't be caught, and the transaction is rolled back.

**Q3. What does "bulkify" mean?**

Writing code so it works for many records at once: no SOQL or DML inside loops, and one query or one DML for the whole list.

**Q4. How do you avoid a SOQL query inside a loop?**

Either read the related data in the main query with a relationship query, or collect the Ids in a Set, query once into a Map and look up from the Map.

**Q5. How can you check how many queries you have used?**

With `Limits.getQueries()`, and compare it with `Limits.getLimitQueries()`.

**Q6. How did you load 150 records with 3 DML statements?**

I built the records in a loop, then used one `insert` per object (job, candidates, applications) instead of one per record.

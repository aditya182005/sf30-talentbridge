# Day 9: Questions the Client Asks

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Project:** TalentBridge Recruitment App
**Day 9 of 30 · Week 2: Core Apex**

## Goal of the day
Answer the client's Monday questions with SOQL. The client brief: *"Every Monday we need to know: which open jobs have no applicants, how many applications are at each stage, and who is in the interview stage for which client."*

---

# Part 1: Concepts I learned

## 1. What is SOQL?
SOQL (Salesforce Object Query Language) is used to read records from Salesforce. It looks like SQL, but it queries Salesforce objects and fields.

```text
SELECT fields FROM object WHERE condition
```

## 2. Where I run SOQL

| Place | Used for | Notes |
|---|---|---|
| **Query Editor** tab | Plain queries and reading results | No semicolon, and no bind variables |
| **Execute Anonymous** (Apex) | Queries inside code, loops and bind variables | Wrap the query in square brackets `[ ]` |

## 3. Child-to-parent queries (dot notation with `__r`)
Starting from the child object, I can reach its parent's fields with the relationship name and `__r`.

- `Candidate__r.Name` is the name of the Application's Candidate.
- `Job_Opening__r.Client__r.Name` goes **two levels up**: Application → Job Opening → Account.

## 4. Parent-to-child queries (subquery)
Starting from the parent, a subquery in brackets returns its children, using the **child relationship name**:

```sql
SELECT Name, (SELECT Name FROM Applications__r) FROM Job_Opening__c
```

If the name isn't recognized, check the **Child Relationship Name** on the Application's Job Opening field and add `__r`.

## 5. Aggregate queries
`COUNT()` with `GROUP BY` counts records in each group. In Apex, the results come back as `AggregateResult` objects, and I read them with `row.get('name')`.

## 6. Bind variables
A bind variable passes an Apex variable into a query with a colon, like `:minYears`. It's always treated as a **value**, never as part of the query.

## 7. Important navigation paths

| Task | Navigation |
|---|---|
| Run a plain query | Developer Console → Query Editor tab → type the query → Execute |
| Run Apex with a query | Debug → Open Execute Anonymous Window → tick Open Log |
| Find the child relationship name | Object Manager → Application → Fields & Relationships → Job Opening |

---

# Part 2: Practical steps

## 9.1 Two queries in the Query Editor

### Query 1: open jobs with no applicants
```sql
SELECT Name, Client__r.Name
FROM Job_Opening__c
WHERE Status__c = 'Open' AND Applicant_Count__c = 0
```

**Result: 0 rows.** That is the answer: every open job already has applicants. Java Lead has none, but it's Closed, so it isn't included.

<img width="756" height="656" alt="Screenshot 2026-12-20 124336" src="https://github.com/user-attachments/assets/182df3a8-1204-4786-9015-7570d14a24bf" />

### Query 2: who is at Interview, for which client
```sql
SELECT Name, Candidate__r.Name, Job_Opening__r.Name, Job_Opening__r.Client__r.Name
FROM Application__c
WHERE Stage__c = 'Interview'
```

**Result: 1 row.** APP-0001, Priya Sharma, Salesforce Developer. The query walks from the child (Application) up to its parents with `__r`, two levels up to the client.

The grid shows the client column as `[object Object]`. That's how the Query Editor displays a value two levels up, and the query itself is correct.

<img width="757" height="656" alt="Screenshot 2026-12-20 124609" src="https://github.com/user-attachments/assets/2942f837-82a4-47b1-bdf2-0dd4ca31fef5" />

## 9.2 Parent to children

One query returns every job with its applications, using a subquery on the child relationship:

```sql
SELECT Name, (SELECT Name, Stage__c, Candidate__r.Name FROM Applications__r)
FROM Job_Opening__c
```

The relationship name `Applications__r` worked as the child relationship name for Application's Job Opening field.

## 9.3 Count by stage in Apex

Ran in the **Execute Anonymous Window** with **Open Log** ticked:

```apex
for (AggregateResult row : [SELECT Stage__c, COUNT(Id) total
 FROM Application__c GROUP BY Stage__c]) {
 System.debug(row.get('Stage__c') + ': ' + row.get('total'));
}
```

| Code | What it does |
|---|---|
| `[SELECT Stage__c, COUNT(Id) total FROM Application__c GROUP BY Stage__c]` | Counts applications in each stage, naming the count `total`. |
| `for (AggregateResult row : ...)` | Loops through one result per stage. |
| `row.get('Stage__c')` and `row.get('total')` | Reads the stage and the count from each result. |
| `System.debug(...)` | Writes each line to the log. |

**Result:**
```text
Applied: 4
Interview: 1
```

<img width="1119" height="663" alt="Screenshot 2026-12-20 125020" src="https://github.com/user-attachments/assets/1a0bc205-4535-4449-8e49-c01eb051e8ab" />

---

## What I built
- **Child-to-parent** queries that walk up two levels with `__r`
- A **subquery** that lists every job with its applications
- An **aggregate query** that counts applications by stage
- A **bind-variable** query for candidates by experience

## Biggest learning
Child-to-parent queries use dot notation with `__r`, and parent-to-child queries use a subquery.

---

## Bonus challenge: bind variable

Ran in the **Execute Anonymous Window**:

```apex
Decimal minYears = 2;
List<Candidate__c> result = [SELECT Name, Total_Experience__c
 FROM Candidate__c
 WHERE Total_Experience__c >= :minYears];
for (Candidate__c c : result) {
 System.debug(c.Name + ': ' + c.Total_Experience__c);
}
```

| Code | What it does |
|---|---|
| `Decimal minYears = 2;` | The value to filter by. |
| `WHERE Total_Experience__c >= :minYears` | The colon passes the variable into the query. |
| `for (Candidate__c c : result)` | Loops through the matching candidates and logs each one. |

**Result:** candidates with 2 or more years of experience:
```text
Priya Sharma: 3.0
Rahul Verma: 2.0
Anita Das: 4.0
```

Arjun (1.5), Kiran (1) and Sneha (0) are filtered out.

<img width="1119" height="665" alt="Screenshot 2026-12-20 125443" src="https://github.com/user-attachments/assets/8181a9e3-5ea7-4b26-b8cb-5e021ce4361b" />

**Why are bind variables safer than building the query as a string?** A bind variable is always treated as a value and never as query code, so input can't change the meaning of the query (SOQL injection), whereas joining text into a query string can be tricked.

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| SOQL | Language for reading Salesforce records |
| Child-to-parent | Dot notation with `__r`, like `Job_Opening__r.Name` |
| Parent-to-child | Subquery using the child relationship name |
| `COUNT()` with `GROUP BY` | Counts records in each group |
| `AggregateResult` | Row type returned by aggregate queries |
| Bind variable | `:variable`, treated as a value |
| Query Editor | Plain queries, no semicolon and no bind variables |

## Interview questions

**Q1. What is the difference between child-to-parent and parent-to-child queries?**

Child-to-parent uses dot notation through the relationship, such as `Job_Opening__r.Client__r.Name`. Parent-to-child uses a subquery on the child relationship name, such as `(SELECT Name FROM Applications__r)`.

**Q2. How do you count records by group in SOQL?**

With `COUNT()` and `GROUP BY`, and in Apex I read each `AggregateResult` with `row.get(...)`.

**Q3. What is a bind variable?**

An Apex variable used inside a query with a colon, like `:minYears`.

**Q4. Why are bind variables safer than string queries?**

They're treated only as values, so input can't change the query's structure, which protects against SOQL injection.

**Q5. What did Query 1 returning no rows tell you?**

That every open job already has applicants.

**Q6. Where can you not use bind variables?**

In the Query Editor tab, since they work only inside Apex code.

# Day 17: Settings the Client Can Change

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Project:** TalentBridge Recruitment App
**Day 17 of 30 · Week 3: Real-World Apex**

## Goal of the day
The client brief: *"We want to limit how many active applications one candidate can have. We are not sure if the right number is 1, 2 or 3, and we will change our minds."*

I built a **Custom Metadata type** to hold the number, a **RecruitingSettings** class that reads it safely, and a **trigger rule** that enforces it. The client can change the limit in Setup with no developer and no deployment.

---

# Part 1: Concepts I learned

## 1. Why not hard-code the number?

If the limit is written inside the class, every change means editing code, testing and deploying. Values that the client may change belong in configuration, not in code.

## 2. Where can the number live?

| Option | Problem |
|---|---|
| A constant in the class | Every change needs a developer and a deployment. |
| Custom Setting | The values are data, so they don't deploy and must be re-typed in each org. |
| **Custom Metadata** | Records are metadata: they deploy with the code, Apex reads them without a SOQL query, and tests can see them. |

## 3. Key terms

| Term | Meaning |
|---|---|
| Custom Metadata Type | A template for settings, with an API name ending in `__mdt` |
| Custom Metadata record | One row of settings, such as the Default record |
| `getInstance('Default')` | Reads a record by its API name with no SOQL query |
| `@TestVisible` | Lets a test class use a private variable |
| Safe default | A fallback value used when the record is missing, so the code never crashes |

## 4. Counting in bulk

To check a limit for many records at once, I use **one aggregate query** with `COUNT ... GROUP BY`, store the counts in a Map, and check each record from the Map. A query inside a loop would break at 100 records.

## 5. Important navigation paths

| Task | Navigation |
|---|---|
| Create the type | Setup → Custom Metadata Types → New Custom Metadata Type |
| Add a field | Custom Metadata Types → Recruiting Setting → Custom Fields → New |
| Create or edit a record | Custom Metadata Types → Recruiting Setting → Manage Records |
| Create a class | Developer Console → File → New → Apex Class |
| Test the rule | Applications tab → New |

---

# Part 2: Practical steps

## 17.1 The Recruiting Setting type

Created a Custom Metadata Type **Recruiting Setting** (`Recruiting_Setting__mdt`) with two number fields:

| Field | Type | API name |
|---|---|---|
| Max Active Applications | Number(2, 0) | `Max_Active_Applications__c` |
| Stale After Days | Number(3, 0) | `Stale_After_Days__c` |

The Custom Fields list shows both fields as Number with no decimal places:

<img width="1119" height="599" alt="Screenshot 2026-12-28 160902" src="https://github.com/user-attachments/assets/b8f79d3f-f3b4-4394-ac35-15361cbd01b4" />

## 17.2 The Default record

Added one record with the label and name **Default**:

| Field | Value |
|---|---|
| Max Active Applications | 1 |
| Stale After Days | 14 |

<img width="1119" height="599" alt="Screenshot 2026-12-28 160751" src="https://github.com/user-attachments/assets/60233b94-1731-4ac7-bca8-838540c8485e" />

## 17.3 Read the setting safely

```apex
public with sharing class RecruitingSettings {
    @TestVisible private static Recruiting_Setting__mdt cached;
    public static Recruiting_Setting__mdt current() {
        if (cached == null) {
            cached = Recruiting_Setting__mdt.getInstance('Default');
        }
        if (cached == null) { // record missing: fall back to safe defaults
            cached = new Recruiting_Setting__mdt(
                Max_Active_Applications__c = 3, Stale_After_Days__c = 14);
        }
        return cached;
    }
}
```

| Code | What it does |
|---|---|
| `@TestVisible private static ... cached` | Remembers the setting for this transaction and lets a test replace it. |
| `if (cached == null)` | Reads the setting only the first time. |
| `getInstance('Default')` | Reads the Default record by name, with no query cost. |
| Second `if (cached == null)` | If the record is missing or deleted, builds a safe one in memory instead of crashing. |
| `Max_Active_Applications__c = 3` | The fallback limit, used only when the record is missing. |
| `return cached;` | Returns the setting. |

<img width="1119" height="662" alt="Screenshot 2026-12-28 160933" src="https://github.com/user-attachments/assets/41e28ca0-b5d1-4983-91ad-72d9975a949a" />

**Check in Execute Anonymous:**

```apex
System.debug(RecruitingSettings.current().Max_Active_Applications__c);
```

**Result:**
```text
DEBUG|1
```

It returns 1, the value of my Default record.

<img width="1118" height="664" alt="Screenshot 2026-12-28 161013" src="https://github.com/user-attachments/assets/724dbbe0-5ee3-4498-88be-357c87bd4c84" />

## 17.4 The rule in the handler

Added a new method to `ApplicationTriggerHandler`:

```apex
public static void limitActiveApplications(List<Application__c> incoming) {
    Integer maxActive = RecruitingSettings.current().Max_Active_Applications__c.intValue();
    Set<Id> candidateIds = new Set<Id>();
    for (Application__c a : incoming) {
        candidateIds.add(a.Candidate__c);
    }
    Map<Id, Integer> active = new Map<Id, Integer>();
    for (AggregateResult row : [SELECT Candidate__c c, COUNT(Id) n FROM Application__c
                                WHERE Candidate__c IN :candidateIds
                                AND Stage__c NOT IN ('Hired', 'Rejected')
                                GROUP BY Candidate__c]) {
        active.put((Id) row.get('c'), (Integer) row.get('n'));
    }
    for (Application__c a : incoming) {
        Integer count = active.containsKey(a.Candidate__c) ? active.get(a.Candidate__c) : 0;
        if (count >= maxActive) {
            a.addError('This candidate already has ' + count
                + ' active applications (limit ' + maxActive + ').');
        }
        active.put(a.Candidate__c, count + 1);
    }
}
```

| Code | What it does |
|---|---|
| `RecruitingSettings.current()...intValue()` | Reads the limit from the setting and turns it into an Integer. |
| `candidateIds` | Collects the candidates being saved. |
| `SELECT Candidate__c c, COUNT(Id) n ... GROUP BY Candidate__c` | One query that counts each candidate's active applications. |
| `Stage__c NOT IN ('Hired', 'Rejected')` | "Active" means not finished. |
| `active.put((Id) row.get('c'), (Integer) row.get('n'))` | Stores each candidate's count in a Map. |
| `containsKey(...) ? ... : 0` | A candidate with no active applications counts as 0. |
| `if (count >= maxActive)` | Blocks the new application when the candidate is at the limit. |
| `active.put(a.Candidate__c, count + 1)` | Counts the new application too, so two in the same batch are handled. |

<img width="1119" height="664" alt="Screenshot 2026-12-28 161450" src="https://github.com/user-attachments/assets/c5104b4d-56d6-4123-b891-40516348be00" />

## 17.5 Call it from the trigger

The trigger still holds no logic. It only calls the handler.

```apex
trigger ApplicationTrigger on Application__c (before insert, after update) {
    if (Trigger.isBefore && Trigger.isInsert) {
        ApplicationTriggerHandler.blockDuplicates(Trigger.new);
        ApplicationTriggerHandler.limitActiveApplications(Trigger.new);
    }
    if (Trigger.isAfter && Trigger.isUpdate) {
        ApplicationTriggerHandler.closeFilledJobs(Trigger.new, Trigger.oldMap);
    }
}
```

<img width="1119" height="665" alt="Screenshot 2026-12-28 161500" src="https://github.com/user-attachments/assets/bc876874-489c-41e2-a562-84d827e8dc3d" />

## 17.6 Change the rule with no code change

### Step 1: limit = 1, the application is blocked

Created an open job **Admin Consultant** for Orbit Fintech and applied **Arjun Reddy**, who already has an active application.

**Result:**
```text
This candidate already has 1 active applications (limit 1).
```

The save is blocked with "We hit a snag".

<img width="1118" height="602" alt="Screenshot 2026-12-28 161724" src="https://github.com/user-attachments/assets/d1f4a796-efe2-43d3-8525-7bfcf55cf471" />

### Step 2: change the setting to 2

In Setup, I edited the Default record and set Max Active Applications to **2**. I changed no code and did no deployment.

<img width="1119" height="600" alt="Screenshot 2026-12-28 161920" src="https://github.com/user-attachments/assets/388e1f2d-f91b-4762-8903-1189671c6132" />

### Step 3: the same application again

The same application now saves and creates **APP-0156**, with Arjun Reddy on Admin Consultant in stage Applied.

<img width="1118" height="596" alt="Screenshot 2026-12-28 162016" src="https://github.com/user-attachments/assets/60757d07-f87c-4f23-b3a7-7b1f4981bc5e" />

---

## What I built
- A **Recruiting Setting** Custom Metadata type with a Default record
- A **`RecruitingSettings`** class that reads it safely, with fallback defaults
- A **`limitActiveApplications`** rule in the trigger handler, using one aggregate query per batch
- A limit I changed from 1 to 2 in Setup, with no code change and no deployment

## Biggest learning
A business rule that changes often belongs in Custom Metadata. Admins change it in Setup, developers don't redeploy, and a safe default keeps the code from crashing if the record goes missing.

---

## Bonus challenge

**Why is the Default record a better place for this number than a Custom Setting or a constant in the class?**

1. Custom Metadata records are metadata, so they deploy from a test org to production together with the code. Custom Setting values are data and must be re-typed in every org.
2. A constant needs a developer and a deployment for every change. The Default record can be edited by an admin in Setup, and tests can read it too.

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| `__mdt` | A Custom Metadata Type |
| `getInstance('Name')` | Reads a record by name, with no SOQL query |
| Custom Metadata vs Custom Setting | Metadata deploys with the code. Setting values are data. |
| Safe default | A fallback value used when the record is missing |
| `@TestVisible` | Lets a test replace the cached setting |
| `COUNT ... GROUP BY` | One query counts everyone, so it is bulk-safe |
| `count + 1` after each record | Handles two applications for one candidate in the same batch |

## Interview questions

**Q1. How do you avoid hard-coding values in Apex?**

I move values that can change into configuration instead of writing them in the class. For business rules I use Custom Metadata, so an admin can change the value in Setup and the code reads it. My limit on active applications lives in the Default record of `Recruiting_Setting__mdt`, not in the trigger handler.

**Q2. What is the difference between Custom Metadata and Custom Settings?**

Custom Metadata records are metadata, so they deploy with the code from a sandbox to production. Custom Setting values are data, so they don't deploy and must be re-entered in every org. Tests can also read Custom Metadata.

**Q3. Why can Apex read Custom Metadata without using a SOQL query?**

`getInstance('Name')` reads the record from the metadata cache, not from the database, so it doesn't count against the 100 SOQL query limit. Reading settings is cheap and safe inside triggers.

**Q4. What is a safe default, and why use one?**

A fallback value the code uses when the setting record is missing or deleted. In `RecruitingSettings.current()`, if `getInstance('Default')` returns null, the class builds an in-memory setting with a limit of 3. Without it, the code would throw a null reference error and block every Application save.

**Q5. How would you test code that depends on a Custom Metadata record?**

I make the setting `@TestVisible private static`, so the test can replace it with `RecruitingSettings.cached = new Recruiting_Setting__mdt(Max_Active_Applications__c = 1, ...)`. Then the test checks the rule without depending on what is saved in the org.

**Q6. Why does the limit check use one aggregate query instead of a query per record?**

A query inside a loop breaks at 100 records with `Too many SOQL queries: 101`. My method collects the candidate Ids first and runs one `COUNT ... GROUP BY Candidate__c` query. It stores the counts in a Map and checks every record from the Map, so it works for 1 record or 200.

**Q7. Why does the code add 1 to the count after each record?**

If two new applications for the same candidate arrive in one batch, the query only counts the ones already saved. Adding 1 to the Map after each record makes the second one see the first, so the limit still holds inside a batch.

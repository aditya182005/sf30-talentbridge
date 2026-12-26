# Day 15: Each Client Sees Only Its Own Jobs

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Project:** TalentBridge Recruitment App
**Day 15 of 30 · Week 3: Real-World Apex**

## Goal of the day
The client brief: *"Nimbus Software's hiring manager must never see Orbit Fintech's jobs. Clients compete for the same people."*

I made Job Openings **private**, then used **Apex managed sharing** to share each job only with that client's hiring manager.

---

# Part 1: Concepts I learned

## 1. The three layers

| Layer | What it does |
|---|---|
| Org-wide default (OWD) | Sets the most restrictive access to an object. Here: Job Opening is **Private**. |
| Manager field | A lookup on Account saying which user manages each client |
| Apex sharing | A class that gives each client's hiring manager **Read** access to that client's jobs |

Sharing can only **open access up**, never take it away. So I lock the object down first, then share back what each user needs.

## 2. Key terms

| Term | Meaning |
|---|---|
| Controlled by Parent | A detail record (Application) follows the access of its master (Job Opening). It has no setting of its own. |
| `Job_Opening__Share` | The table that stores who has access to which job. It exists only when the OWD is Private or Public Read Only. |
| Apex Sharing Reason | A label stored on each share. Shares with a custom reason **survive an owner change**, while manual shares don't. |
| `RowCause` | The field on a share record that holds that reason |
| `AccessLevel` | `Read` or `Edit` |

## 3. `with sharing` vs `without sharing`

| Keyword | Effect |
|---|---|
| `with sharing` | The class respects the running user's record access |
| `without sharing` | The class ignores record-level access and sees every record |

Neither keyword enforces object or field permissions.

## 4. Admins see everything
A System Administrator can see all records regardless of sharing, so the only real test is to log in **as the Hiring Manager**.

## 5. Important navigation paths

| Task | Navigation |
|---|---|
| Change org-wide defaults | Setup → Sharing Settings → Edit |
| Create a sharing reason | Setup → Object Manager → Job Opening → Apex Sharing Reasons → New |
| Add an Account field | Setup → Object Manager → Account → Fields & Relationships → New |
| Log in as a user | Setup → Users → Users → Login |

---

# Part 2: Practical steps

## 15.1 Make job openings private

1. **Setup → Sharing Settings → Edit** (Organization-Wide Defaults).
2. Set **Job Opening** to **Private**.
3. Saved and waited for the recalculation.

The result: Job Opening is **Private**, Candidate stays **Public Read/Write**, and Application shows **Controlled by Parent**, because it is a detail record that follows its Job Opening.

<img width="1119" height="600" alt="Screenshot 2026-12-26 114018" src="https://github.com/user-attachments/assets/d47f4920-7ff9-44ed-a670-71bb02192808" />

### Apex Sharing Reason
**Object Manager → Job Opening → Apex Sharing Reasons → New**

| Field | Value |
|---|---|
| Reason Label | `Hiring Manager` |
| Reason Name | `Hiring_Manager` |

This creates the row cause `Hiring_Manager__c`, which the code uses.

## 15.2 Who manages each client

1. **Object Manager → Account → Fields & Relationships → New → Lookup Relationship → User**.
2. Label **Hiring Manager**, API name `Hiring_Manager__c`.
3. Opened **Nimbus Software** and set **Hiring Manager** to my Hiring Manager user from Day 5.
4. Left **Orbit Fintech** empty.

<img width="1115" height="596" alt="Screenshot 2026-12-26 121418" src="https://github.com/user-attachments/assets/a6649753-d252-478d-a73a-29079675996d" />

## 15.3 Share jobs in Apex

Created the class **JobSharing**. It compiles only after the Job Opening is private, because the `Job_Opening__Share` object doesn't exist before that.

```apex
public with sharing class JobSharing {
    public static void shareWithHiringManagers(List<Job_Opening__c> jobs) {
        Set<Id> clientIds = new Set<Id>();
        for (Job_Opening__c job : jobs) {
            clientIds.add(job.Client__c);
        }
        Map<Id, Account> clients = new Map<Id, Account>(
            [SELECT Id, Hiring_Manager__c FROM Account WHERE Id IN :clientIds]);
        List<Job_Opening__Share> shares = new List<Job_Opening__Share>();
        for (Job_Opening__c job : jobs) {
            Account client = clients.get(job.Client__c);
            if (client == null || client.Hiring_Manager__c == null) {
                continue;
            }
            shares.add(new Job_Opening__Share(
                ParentId = job.Id,
                UserOrGroupId = client.Hiring_Manager__c,
                AccessLevel = 'Read',
                RowCause = Schema.Job_Opening__Share.RowCause.Hiring_Manager__c));
        }
        Database.insert(shares, false);
    }
}
```

| Code | What it does |
|---|---|
| `public with sharing class` | The class respects the running user's record access. |
| First loop, `clientIds.add(job.Client__c)` | Collects each client Id once. |
| `new Map<Id, Account>([SELECT ... WHERE Id IN :clientIds])` | **One query** for all the clients, stored by Id. |
| `clients.get(job.Client__c)` | Looks up the job's client in memory. No query inside the loop. |
| `client == null \|\| client.Hiring_Manager__c == null` then `continue` | Skips jobs whose client has no hiring manager, such as Orbit Fintech. |
| `ParentId = job.Id` | The job being shared. |
| `UserOrGroupId = client.Hiring_Manager__c` | The user who gets access. |
| `AccessLevel = 'Read'` | View only. |
| `RowCause = ...Hiring_Manager__c` | Tags the share with my Apex Sharing Reason. |
| `Database.insert(shares, false)` | **One DML** that doesn't stop if one row fails. |

Ran it for every job in the **Execute Anonymous Window**:

```apex
JobSharing.shareWithHiringManagers([SELECT Id, Client__c FROM Job_Opening__c]);
```

The class saved without problems and the run finished with status **Success**.

<img width="1117" height="664" alt="Screenshot 2026-12-26 121225" src="https://github.com/user-attachments/assets/1ce31419-73c6-4da3-8930-1bcb99fc4a0c" />

## 15.4 Check it as the Hiring Manager

Used **Setup → Users → Users → Login** next to the Hiring Manager, then opened **Job Openings → All**.

**Result:** the Hiring Manager sees only **2 jobs**: **Java Lead** and **Salesforce Developer**. Other jobs, such as Orbit Fintech's Bulk Test Job, are not listed.

<img width="1118" height="603" alt="Screenshot 2026-12-26 121141" src="https://github.com/user-attachments/assets/ec8d4c1e-93a0-466d-8526-24875a4bc165" />

---

## Problem I hit
My `JobSharing` class wouldn't compile:

```text
No such column 'Hiring_Manager__c' on entity 'Account'
Variable does not exist: Hiring_Manager__c
```

The Account field didn't exist yet with that exact API name. Creating the **Hiring Manager** lookup on Account with the API name `Hiring_Manager__c` fixed it. The `RowCause.Hiring_Manager__c` line never errored, which showed the Apex Sharing Reason was already correct.

---

## What I built
- Made **Job Opening private** with an org-wide default
- Added a **Hiring Manager lookup** on Account
- An Apex **`JobSharing`** class that shares each job only with its client's hiring manager, using one query and one DML
- Verified it by **logging in as the Hiring Manager**

## Biggest learning
Sharing can only open access up, so lock the object down first and then share back exactly what each user needs.

---

## Bonus challenge: `with sharing` vs `without sharing`

**What changing it does:**
1. `with sharing` makes the class respect the running user's record access, so its queries return only records that user can see. `without sharing` ignores that and sees every record.
2. Use `with sharing` by default, and `without sharing` only for system-level tasks that must see everything. Neither keyword enforces object or field permissions.

Then I changed it back to `with sharing`.

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| OWD | The most restrictive access, and sharing can only open it up |
| Controlled by Parent | A detail record follows its master's access |
| `Job_Opening__Share` | Exists only for Private or Public Read Only objects |
| Apex Sharing Reason | The row cause that survives an owner change |
| `with sharing` | Respects the user's record access |
| `without sharing` | Sees all records |
| Admins | See everything, so test as the real user |
| One query, one DML | Set + Map, then `Database.insert(shares, false)` |

## Interview questions

**Q1. How do you restrict which records a user sees?**

First set the org-wide default to Private. Then open access back up with sharing (roles, sharing rules, manual sharing), and use Apex managed sharing when the rule is too complex for Setup.

**Q2. What is an org-wide default?**

The baseline access to an object for users who don't own the record. Sharing can only make access wider than it, never narrower.

**Q3. What does Controlled by Parent mean?**

A detail record in a master-detail relationship has no sharing settings of its own, and it follows the access of its master.

**Q4. What is Apex managed sharing and why use a sharing reason?**

Creating share records in Apex. A custom Apex Sharing Reason tags those shares so they survive an owner change, while manual shares are removed.

**Q5. What is the difference between `with sharing` and `without sharing`?**

`with sharing` respects the running user's record access, and `without sharing` ignores it. Use `with sharing` by default.

**Q6. Why test as the Hiring Manager and not as an admin?**

Admins see all records regardless of sharing, so only a limited user shows whether the sharing really works.

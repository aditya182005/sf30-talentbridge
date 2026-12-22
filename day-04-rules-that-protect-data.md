# Day 4: Rules That Protect the Data

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Week 1:** Platform Basics · Day 4 of 30
**Project:** TalentBridge Recruitment App

## Goal of the day
Stop bad data from getting in, and show useful information at a glance. The client brief: *"Recruiters typed '-2' years of experience by mistake, and someone added applications to a job that was already closed. Stop both. Also, show us at a glance whether a candidate has enough experience for the job."*

---

# Part 1: Concepts I learned

## 1. What is a Validation Rule?
A Validation Rule checks the data when a record is saved. If the **error condition formula** is **true**, Salesforce blocks the save and shows an error message. So the formula describes what is *wrong*, not what is right.

## 2. Error location
- **Field:** shows the error under a specific field.
- **Top of Page:** shows the error in a banner at the top of the form.

## 3. Functions and operators used

| Function | Purpose |
|---|---|
| `AND(a, b)` | True only when both conditions are true |
| `ISNEW()` | True only when the record is being created |
| `ISPICKVAL(field, "value")` | Checks a picklist value, since picklists can't be compared with `=` |
| `<`, `>=` | Less than, greater than or equal to |

## 4. What is `__r`?
`__r` is the relationship name used to reach fields on a **parent record**. `Job_Opening__r.Status__c` means the Status of the Job Opening that the Application belongs to. A formula that reads fields from a related object is called a **cross-object formula**.

## 5. What is a Formula field?
A Formula field is calculated automatically from other fields, and it can't be edited by hand. It can return a Checkbox, Text, Number, Date and more. Mine returns a **Checkbox**.

## 6. Validation Rule vs Formula field

| | Validation Rule | Formula field |
|---|---|---|
| Purpose | Blocks bad data | Shows a calculated value |
| When it runs | When a record is saved | Whenever the record is viewed |
| Result | An error message | A value, such as a ticked box |

## 7. Important navigation paths

| Task | Navigation |
|---|---|
| Add a validation rule | Setup → Object Manager → object → Validation Rules → New |
| Add a formula field | Object Manager → Application → Fields & Relationships → New → Formula |
| Test a rule | Create or edit a record that breaks it |

---

# Part 2: Practical steps

## 4.1 No negative experience

1. Went to **Object Manager → Candidate → Validation Rules → New**.
2. Set **Rule Name** to `Experience_Not_Negative` and ticked **Active**.
3. Entered the **Error Condition Formula**:
```text
Total_Experience__c < 0
```
4. Set **Error Message** to `Experience cannot be negative.`
5. Set **Error Location** to **Field**, and chose **Total Experience**.
6. Clicked **Save**.

<img width="1118" height="599" alt="Screenshot 2026-12-15 141027" src="https://github.com/user-attachments/assets/b423accc-9147-44ef-ab8d-f475cd8476b0" />


## 4.2 No applying to closed jobs

1. Went to **Object Manager → Application → Validation Rules → New**.
2. Set **Rule Name** to `Job_Must_Be_Open` and ticked **Active**.
3. Entered the **Error Condition Formula**:
```text
AND(
 ISNEW(),
 ISPICKVAL(Job_Opening__r.Status__c, "Closed")
)
```
4. Set **Error Message** to `This job is closed and cannot take new applications.`
5. Set **Error Location** to **Top of Page**.
6. Clicked **Save**.

<img width="1119" height="601" alt="Screenshot 2026-12-15 140959" src="https://github.com/user-attachments/assets/8f31cf39-74ec-4635-ab5f-57c5bed55a08" />
### Test it
Created a new Application for **Sneha Rao** on **Java Lead**, which is a Closed job. Salesforce blocked the save with the banner **"This job is closed and cannot take new applications."**

<img width="1119" height="600" alt="Screenshot 2026-12-15 141309" src="https://github.com/user-attachments/assets/ebf00eca-4b69-4578-ae5d-f11ad75ee50b" />

## 4.3 Meets Experience

1. Went to **Object Manager → Application → Fields & Relationships → New → Formula**.
2. Set **Field Label** to `Meets Experience` and **Formula Return Type** to **Checkbox**.
3. Entered the formula:
```text
Candidate__r.Total_Experience__c >= Job_Opening__r.Min_Experience__c
```
4. Clicked **Check Syntax**, then **Next → Next → Save**.

<img width="1118" height="601" alt="Screenshot 2026-12-15 141716" src="https://github.com/user-attachments/assets/f95520f4-2016-465c-a772-e23439ee4a59" />

### Check the three Applications

| Application | Candidate (experience) | Job (minimum) | Meets Experience |
|---|---|---|---|
| Priya → Salesforce Developer | 3 | 2 | Ticked |
| Arjun → QA Engineer | 1.5 | 1 | Ticked |
| Sneha → QA Engineer | 0 | 1 | Not ticked |


---

## What I built
- A validation rule that stops **negative experience** on Candidate
- A validation rule that stops **new applications on closed jobs**
- A **Meets Experience** checkbox formula on Application that reads fields from both parents

## Biggest learning
`ISNEW()` makes a validation rule apply only to new records, so existing applications can still be updated.

---

## Bonus challenge: why `ISNEW()`?
**Why does the closed-job rule use `ISNEW()`?** It makes the rule fire only when an Application is first created.

**What would go wrong without it?** The rule would check every save. Once a client closes a job that already has applications, recruiters couldn't update any existing application on it. For example, they couldn't move a candidate's Stage to Interview or Hired.

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| Validation Rule | Blocks the save when its formula is true |
| Error Condition Formula | Describes what is wrong |
| Error Location | Field or Top of Page |
| `ISNEW()` | True only when creating a record |
| `ISPICKVAL()` | Checks a picklist value |
| `__r` | Reaches fields on a parent record |
| Cross-object formula | Formula that reads a related object's fields |
| Formula field | Calculated value that can't be edited by hand |

## Interview questions

**Q1. What is a validation rule?**

A rule that checks data when a record is saved. If its formula is true, the save is blocked and an error message is shown.

**Q2. Why use `ISNEW()` in a validation rule?**

So the rule applies only when the record is created, and later edits to existing records aren't blocked.

**Q3. How do you check a picklist value in a formula?**

With `ISPICKVAL(field, "value")`, because picklists can't be compared with a plain equals sign.

**Q4. What is a cross-object formula?**

A formula that uses fields from a related record through the relationship, such as `Candidate__r.Total_Experience__c`.

**Q5. What is the difference between a validation rule and a formula field?**

A validation rule blocks bad data when saving, whereas a formula field shows a calculated value.

**Q6. What does `__r` mean?**

It's the relationship name used to reach a parent record's fields from a child record.

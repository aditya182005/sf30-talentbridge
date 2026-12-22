# Day 6: Interview Reminders with Flow

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Project:** TalentBridge Recruitment App
**Day 6 of 30**

## Goal of the day
Automate a follow-up that recruiters keep forgetting, with no code. The client brief: *"When an application reaches the Interview stage, the job's recruiter must set up the interview within two days. Half the time nobody remembers."* A record-triggered Flow now remembers for them.

---

# Part 1: Concepts I learned

## 1. What is a Flow?
A Flow is a point-and-click automation built in Flow Builder. It runs a sequence of steps, such as creating or updating records, without writing code.

## 2. What is a Record-Triggered Flow?
A Flow that starts automatically when a record is created or updated. Mine runs on the **Application** object.

## 3. Entry conditions
The rules that decide whether the Flow runs. Mine is `Stage__c` **Equals** `Interview`. If the record doesn't meet the condition, the Flow doesn't run.

## 4. When to run: "Only when a record is updated to meet the condition requirements"
The Flow runs only when a record *newly* meets the condition. If Stage is already Interview and the record is saved again, the Flow doesn't run, so no duplicate task is created.

## 5. Optimize the Flow for: Actions and Related Records
This setting is used when the Flow creates or changes **other** records, such as a Task. (The other option, Fast Field Updates, is for changing the triggering record itself.)

## 6. The Create Records element
An element that creates a new record. Mine creates one **Task**, with its field values set manually.

| Task field | Value | Purpose |
|---|---|---|
| Subject | `Schedule interview` | What the task is |
| Related To ID | Triggering Application's Record ID | Links the task to the Application |
| Priority | `High` | Makes it stand out |
| Assigned To ID | Application's Job Opening's Owner ID | Sends it to the job's owner |
| Due Date Only | `DueDate` (a formula resource) | When it is due |

Applications are detail records and have no owner of their own, so the task goes to the **job's owner**.

## 7. Formula resource
A reusable value built inside the Flow. My `DueDate` resource is a **Date** formula:
```text
TODAY() + 2
```
So the task is due two days from today.

## 8. Why Allow Activities matters
A task can only be linked to a record whose object has **Allow Activities** ticked. That is why I ticked it on Application on Day 3.

## 9. Debug
The Debug button runs the Flow against a chosen record in **rollback mode**, so nothing is saved, and shows what happened step by step.

## 10. Important navigation paths

| Task | Navigation |
|---|---|
| Create a Flow | Setup → Flows → New Flow → Record-Triggered Flow |
| Add a formula resource | Flow Builder → Toolbox → New Resource → Formula |
| Test a Flow | Flow Builder → Debug |
| See the created task | Open the Application → Activity section |

---

# Part 2: Practical steps

## 6.1 Start the Flow

1. Went to **Setup → Flows → New Flow → Record-Triggered Flow**.
2. Set **Object** to **Application**.
3. Set **Trigger** to **A record is created or updated**.
4. Set the condition: **Stage__c Equals Interview** (all conditions must be true).
5. Set **When to Run the Flow for Updated Records** to **Only when a record is updated to meet the condition requirements**.
6. Set **Optimize the Flow for** to **Actions and Related Records**.

## 6.2 Create the task

1. Added a **Date formula resource** named `DueDate` with the formula `TODAY() + 2`.
2. Added a **Create Records** element named `Create Interview Task`.
3. Set **How to set record field values** to **Manually**, and **Object** to **Task**.
4. Set the fields: Due Date Only = `DueDate`, Assigned To ID = Triggering Application > Job Opening > Owner ID, Priority = `High`, Subject = `Schedule interview`, and Related To ID = Triggering Application > Record ID.

The finished Flow, **Interview Reminder - V1**, saved and **Active**:

<img width="1118" height="601" alt="Screenshot 2026-12-17 163659" src="https://github.com/user-attachments/assets/a045f8d6-e340-419d-9986-81919627c61e" />

## 6.3 Activate and test

1. Saved the Flow as **Interview Reminder** and clicked **Activate**.
2. Moved **Priya's** application (APP-0001) to the **Interview** stage.
3. A task was created: **Schedule interview**, assigned to me, status Not Started, **Priority High**, **Due Date 12/19/2026** (two days after creation), related to **APP-0001**.

<img width="1118" height="600" alt="Screenshot 2026-12-17 162839" src="https://github.com/user-attachments/assets/68340ab7-0694-442d-beb4-8b1b647ffe87" />

### Save again without changes
Opened APP-0001 and saved it again, without changing anything. **No second task appeared.** Activity still shows one **Schedule interview** task due Dec 19.

<img width="1119" height="596" alt="Screenshot 2026-12-17 163509" src="https://github.com/user-attachments/assets/16169b34-30e5-424b-b0ef-812ed3c98603" />

**Why not?** The Flow is set to run only when a record is updated to meet the condition. Stage was already Interview, so the record didn't newly meet it. If Stage moved to another value and back to Interview, the Flow would run again.

---

## What I built
- A **record-triggered Flow** on Application
- A trigger that fires only when Stage becomes **Interview**
- A **High-priority "Schedule interview" task**, due in 2 days, assigned to the job's owner
- A tested result: one task on the first change, and no duplicate on a second save

## Biggest learning
Setting the Flow to run only when a record is updated to meet the condition stops duplicate tasks on every save.

---

## Bonus challenge: Debug on Arjun's application
Ran **Debug** on Arjun's application, whose Stage is **Applied**.

**Result:** the run shows **Not Triggered**. Under Run Details, **Start Condition Requirements** says the triggering record didn't meet the start conditions, and the entry condition reads **Stage__c (Applied) Equals Interview**.

**One-line answer:** no task was created because Arjun's Stage is Applied, not Interview, so the entry condition wasn't met and the Create Records element never ran.

<img width="1119" height="599" alt="Screenshot 2026-12-17 163417" src="https://github.com/user-attachments/assets/d7e6a3ba-6e28-4197-8f96-56cd9e59f8d6" />

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| Flow | Point-and-click automation |
| Record-Triggered Flow | Starts when a record is created or updated |
| Entry condition | Decides whether the Flow runs |
| Only when updated to meet the condition | Runs only when the condition is newly met |
| Actions and Related Records | Optimize setting for creating other records |
| Create Records | Element that creates a record, such as a Task |
| Formula resource | Reusable calculated value, such as TODAY() + 2 |
| Allow Activities | Required for linking tasks to an object's records |
| Debug | Test run in rollback mode |

## Interview questions

**Q1. What is a record-triggered Flow?**

An automation that starts when a record is created or updated and meets the entry conditions.

**Q2. How did you prevent duplicate tasks?**

By choosing "Only when a record is updated to meet the condition requirements", so the Flow runs only when Stage newly becomes Interview.

**Q3. Why did the task go to the job's owner?**

Application is a detail record and has no owner of its own, so the Flow reads the owner from the related Job Opening.

**Q4. Why did you have to tick Allow Activities?**

A task can only relate to records of an object that has Allow Activities enabled.

**Q5. What does Debug do?**

It runs the Flow against a selected record in rollback mode, showing each step and whether the entry conditions were met, without saving data.

**Q6. When do you optimize a Flow for Actions and Related Records?**

When the Flow creates or changes records other than the one that triggered it.

# Day 16: When Things Go Wrong

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Project:** TalentBridge Recruitment App
**Day 16 of 30 · Week 3: Real-World Apex**

## Goal of the day
The client brief: *"When something fails, users see a red technical error and call us. We want a clear message for the user, and a record of what really happened for you."*

I built an **Error Log** object, a **custom exception**, a **Logger** class and a **stage service** that fails politely.

---

# Part 1: Concepts I learned

## 1. Exception basics

| Term | Meaning |
|---|---|
| Exception | An error object that stops the code unless it is caught |
| `try { } catch (Type e) { }` | Runs the code, and handles a failure of that type instead of crashing |
| `DmlException` | The built-in error for a failed insert, update or delete |
| Custom exception | My own error type: `public class X extends Exception {}`. The name must end with `Exception`. |
| `throw` | Raises an exception on purpose |
| Stack trace | The lines of code the error passed through |

## 2. The error-handling rules

| Rule | Why |
|---|---|
| Catch only what you can handle | Don't hide errors you can't deal with |
| Log the details for developers | The real message and stack trace are needed to fix it |
| Show users a clear message | They shouldn't see a red technical error |
| Never swallow errors silently | A silent failure is the worst kind |

## 3. Two kinds of failure in this design

| Kind | Example | Handling |
|---|---|---|
| Caller mistake | A stage name that doesn't exist | `throw` an `ApplicationException`, with no data touched and no log |
| System failure | A save that fails | `catch` the `DmlException`, log it, and return a safe value |

## 4. Why the log survives
When the exception is **caught**, the transaction finishes normally and the Error Log insert is saved. If the exception were **thrown again** after logging, the whole transaction would roll back, including the log record.

## 5. Important navigation paths

| Task | Navigation |
|---|---|
| Create an object | Setup → Object Manager → Create → Custom Object |
| Add a field | Object Manager → Error Log → Fields & Relationships → New |
| Create a class | Developer Console → File → New → Apex Class |
| See the logs | Error Logs tab (App Launcher or the navigation bar) |

---

# Part 2: Practical steps

## 16.1 The Error Log object

Created a custom object **Error Log** (`Error_Log__c`) with:
- Record Name: **Auto Number**, format `LOG-{00000}`, starting number 1
- A tab for the object

Three fields:

| Field | Type | API name |
|---|---|---|
| Source | Text (100) | `Source__c` |
| Severity | Picklist: ERROR, WARN, INFO | `Severity__c` |
| Message | Long Text Area (32,768) | `Message__c` |

The Fields & Relationships page shows all of them, with Message as Long Text Area(32768), Severity as a Picklist and Source as Text(100):

<img width="1119" height="600" alt="Screenshot 2026-12-27 122945" src="https://github.com/user-attachments/assets/ffc1476e-f957-47c1-96d6-4b572edf9eb2" />

## 16.2 The three classes

Each class is in its own file.

### Class 1: `ApplicationException`

```apex
public class ApplicationException extends Exception {}
```

| Part | Meaning |
|---|---|
| `extends Exception` | Makes it a real exception type I can throw and catch. |
| `{}` | Nothing to add, because `new ApplicationException('message')` already works. |
| Name ends in `Exception` | Apex requires this for custom exceptions. |

<img width="1118" height="664" alt="Screenshot 2026-12-27 123551" src="https://github.com/user-attachments/assets/ec048e38-16b6-460e-b573-0be11d7701cc" />

### Class 2: `Logger`

```apex
public without sharing class Logger {
    public static void error(String source, Exception e) {
        insert new Error_Log__c(
            Source__c = source,
            Severity__c = 'ERROR',
            Message__c = e.getTypeName() + ': ' + e.getMessage() + '\n' + e.getStackTraceString());
    }
}
```

| Code | What it does |
|---|---|
| `without sharing` | The log is written no matter who triggered the error or what records they can see. |
| `error(String source, Exception e)` | Takes where it happened and the exception. |
| `e.getTypeName()` | The error type, for example `System.DmlException`. |
| `e.getMessage()` | The text Salesforce gives for the error. |
| `e.getStackTraceString()` | The lines of code the error passed through. |
| `insert new Error_Log__c(...)` | Writes one log record. |

<img width="1119" height="664" alt="Screenshot 2026-12-27 123559" src="https://github.com/user-attachments/assets/75ba63b8-8dac-42e1-a7e2-2b6613b1cc6f" />

### Class 3: `StageService`

```apex
public with sharing class StageService {
    public static final Set<String> STAGES = new Set<String>{
        'Applied', 'Screening', 'Interview', 'Offered', 'Hired', 'Rejected'};

    public static Integer moveAll(Set<Id> applicationIds, String stage) {
        if (!STAGES.contains(stage)) {
            throw new ApplicationException('Unknown stage: ' + stage);
        }
        List<Application__c> apps = new List<Application__c>();
        for (Id appId : applicationIds) {
            apps.add(new Application__c(Id = appId, Stage__c = stage));
        }
        try {
            update apps;
            return apps.size();
        } catch (DmlException e) {
            Logger.error('StageService.moveAll', e);
            return 0;
        }
    }
}
```

| Code | What it does |
|---|---|
| `STAGES` | The list of allowed stage names. |
| `if (!STAGES.contains(stage)) throw new ApplicationException(...)` | Fails early on an unknown stage, before touching any data. |
| `new Application__c(Id = appId, Stage__c = stage)` | A clean record with only the Id and Stage (the Day 13 lesson). |
| `try { update apps; return apps.size(); }` | One update for all of them, and returns how many moved. |
| `catch (DmlException e)` | Handles only save failures. |
| `Logger.error('StageService.moveAll', e)` | Records what really happened. |
| `return 0` | Tells the caller nothing moved, with no red error for the user. |

<img width="1119" height="666" alt="Screenshot 2026-12-27 123608" src="https://github.com/user-attachments/assets/6fe4524c-f7a5-465e-8318-0cc87a7285f5" />

## 16.3 Make it fail two ways

### Failure 1: a wrong stage

```apex
try {
    StageService.moveAll(new Set<Id>(), 'Interviewing');
} catch (ApplicationException e) {
    System.debug('Caught: ' + e.getMessage());
}
```

| Code | What it does |
|---|---|
| `new Set<Id>()` | An empty set, because the stage check fails before any data is used. |
| `'Interviewing'` | A wrong name on purpose (the real stage is `Interview`). |
| `catch (ApplicationException e)` | Catches only my own exception type. |

**Result:**
```text
Caught: Unknown stage: Interviewing
```

No Error Log record is created, because this is a caller mistake and no save was attempted.

<img width="1119" height="648" alt="Screenshot 2026-12-27 123738" src="https://github.com/user-attachments/assets/25dfdfc5-fe14-4d4d-be08-e50d6c6619a1" />

### Failure 2: a failed save

```apex
Application__c app = [SELECT Id FROM Application__c
                      WHERE Candidate__r.Name LIKE 'Load Test%' LIMIT 1];
Set<Id> ids = new Set<Id>{ app.Id };
delete app;
Integer moved = StageService.moveAll(ids, 'Screening');
System.debug('Moved: ' + moved);
```

| Code | What it does |
|---|---|
| `SELECT Id ... LIMIT 1` | Picks one Load Test application. |
| `ids` | Keeps its Id before it is deleted. |
| `delete app;` | Deletes it, so updating it will fail. |
| `moveAll(ids, 'Screening')` | Tries to update the deleted record. |

**Result:**
```text
Moved: 0
```

The user sees no red error, just 0.

<img width="1119" height="665" alt="Screenshot 2026-12-27 123812" src="https://github.com/user-attachments/assets/ca947d23-fe90-48b7-bd08-e6ec5e7d3e93" />

**The log record:** a new record **LOG-00001** appeared on the Error Logs tab:

| Field | Value |
|---|---|
| Source | `StageService.moveAll` |
| Severity | `ERROR` |
| Message | `System.DmlException: Update failed. First exception on row 0 with id ...; first error: ENTITY_IS_DELETED, entity is deleted: []`, followed by the stack trace (`Class.StageService.moveAll: line 14, column 1`, `AnonymousBlock: line 5, column 1`) |

The stack trace points to line 14, the `update apps;` line.

<img width="1118" height="596" alt="Screenshot 2026-12-27 131514" src="https://github.com/user-attachments/assets/98a90c5f-50c5-49a2-a7a1-2415da978d7a" />

---

## What I built
- An **Error Log** object with Source, Severity and Message
- A custom **`ApplicationException`**
- A **`Logger`** class that records the error type, message and stack trace
- A **`StageService`** that rejects bad input with a clear message and logs real failures quietly

## Biggest learning
Catch only what you can handle, log the details, show a clear message, and never swallow errors silently.

---

## Bonus challenge

**Why is `Logger` declared `without sharing`?**
So the log is written for any user, whatever records they can see, and logging itself never fails because of the user's access.

**Why does the log survive here, but not if the exception were thrown again after logging?**
Because the exception is caught and handled, the transaction finishes normally and the log insert is saved. Rethrowing it would roll back the whole transaction, including the Error Log record.

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| Custom exception | `extends Exception`, and the name ends with `Exception` |
| `throw` / `catch` | Raise an error / handle it |
| `DmlException` | A failed insert, update or delete |
| Fail early | Validate input before touching data |
| Logger | Writes the type, message and stack trace to a record |
| `without sharing` | Logging works for any user |
| Caught vs rethrown | Caught: the log is saved. Rethrown: everything rolls back. |
| Return 0 | A polite result instead of a red error |

## Interview questions

**Q1. How do you handle errors in Apex?**

Catch only what I can handle, log the details for developers, show users a clear message, and never swallow errors silently.

**Q2. What is a custom exception and how do you create one?**

My own error type, made with `public class MyException extends Exception {}`. The name must end with `Exception`, and I `throw` it for problems I detect myself.

**Q3. What is the difference between throwing and catching an exception?**

Throwing raises the error. Catching handles it so the code can continue. An uncaught exception stops the transaction.

**Q4. Why log errors to a custom object?**

The user sees only a friendly message, while developers get the real error type, message and stack trace to fix it.

**Q5. Why would a Logger class be `without sharing`?**

So the log is written for every user regardless of the records they can see.

**Q6. What happens to a log insert if you rethrow the exception afterwards?**

The whole transaction rolls back, including the log record. So the log survives only when the exception is caught.

**Q7. Why validate the input before the DML?**

It fails early with a clear message and avoids touching any data.

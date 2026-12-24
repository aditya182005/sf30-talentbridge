# Day 13: Prove It Works: Test Classes

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Project:** TalentBridge Recruitment App
**Day 13 of 30 · Week 2: Core Apex**

## Goal of the day
Salesforce won't deploy Apex to production without tests (at least 75% coverage). Good teams write tests because they catch mistakes before the client does. Today I tested yesterday's trigger: the duplicate check, the hiring rule, and 200 records at once.

---

# Part 1: Concepts I learned

## 1. Test class building blocks

| Term | Meaning |
|---|---|
| `@IsTest` | Marks a class or method as a test |
| `private class` | Test classes are normally private, because nothing else calls them |
| `@TestSetup` | A method that creates test data once. Every test method starts with a fresh copy of it. |
| Test data isolation | Tests can't see real org records, and everything they create is rolled back |
| `Test.startTest()` / `Test.stopTest()` | Wraps the code being tested and gives it a fresh set of governor limits |
| Code coverage | The percentage of code lines that ran during tests |

## 2. Assertions

| Method | Passes when |
|---|---|
| `Assert.isTrue(x)` | `x` is true |
| `Assert.isFalse(x, 'message')` | `x` is false |
| `Assert.areEqual(expected, actual)` | The two values match |

If an assertion fails, the test fails and shows the message.

## 3. What a good trigger test has
1. Test data in `@TestSetup`
2. One test per rule
3. A 200-record bulk test
4. Asserts that check the result

## 4. Important navigation paths

| Task | Navigation |
|---|---|
| Create a test class | Developer Console → File → New → Apex Class |
| Run tests | Test → New Run → select the class → Run |
| See coverage | Tests tab → Overall Code Coverage panel |

---

# Part 2: Practical steps

## 13.1 The test class

**Developer Console → File → New → Apex Class → `ApplicationTriggerTest`**

```apex
@IsTest
private class ApplicationTriggerTest {
    @TestSetup
    static void makeData() {
        Account client = new Account(Name = 'Test Client');
        insert client;
        Job_Opening__c job = new Job_Opening__c(Name = 'Test Job', Client__c = client.Id,
                                                Status__c = 'Open', Min_Experience__c = 1);
        insert job;
        Candidate__c cand = new Candidate__c(Name = 'Test Candidate',
                                             Email__c = 'test@example.com', Total_Experience__c = 2);
        insert cand;
        insert new Application__c(Job_Opening__c = job.Id, Candidate__c = cand.Id);
    }

    @IsTest
    static void blocksASecondApplicationForTheSameJob() {
        Application__c first = [SELECT Job_Opening__c, Candidate__c FROM Application__c LIMIT 1];
        Application__c again = new Application__c(Job_Opening__c = first.Job_Opening__c,
                                                  Candidate__c = first.Candidate__c);
        Database.SaveResult result = Database.insert(again, false);
        Assert.isFalse(result.isSuccess(), 'a duplicate must be blocked');
        Assert.isTrue(result.getErrors()[0].getMessage().contains('already applied'));
    }
}
```

| Code | What it does |
|---|---|
| `@TestSetup static void makeData()` | Builds the shared data once. |
| Account, Job Opening, Candidate | A test client, an Open job needing 1 year, and a candidate with 2 years, so the Day 4 rules pass. |
| `insert new Application__c(...)` | One application, so the test org starts with exactly 1. |
| `Database.insert(again, false)` | Tries to save the duplicate without throwing, and returns a result. |
| `Assert.isFalse(result.isSuccess(), ...)` | The duplicate must be blocked. |
| `getErrors()[0].getMessage().contains('already applied')` | The failure must be my trigger's message, not some other error. |

## 13.2 Two more tests

Added inside the class, before its last closing brace:

```apex
    @IsTest
    static void hiringClosesTheJob() {
        Application__c app = [SELECT Id, Job_Opening__c FROM Application__c LIMIT 1];
        Application__c change = new Application__c(Id = app.Id, Stage__c = 'Hired');
        Test.startTest();
        update change;
        Test.stopTest();
        Job_Opening__c job = [SELECT Status__c FROM Job_Opening__c WHERE Id = :app.Job_Opening__c];
        Assert.areEqual('Closed', job.Status__c);
    }

    @IsTest
    static void handles200ApplicationsAtOnce() {
        Job_Opening__c job = [SELECT Id FROM Job_Opening__c LIMIT 1];
        List<Candidate__c> people = new List<Candidate__c>();
        for (Integer i = 0; i < 200; i++) {
            people.add(new Candidate__c(Name = 'Bulk ' + i,
                       Email__c = 'bulk' + i + '@example.com', Total_Experience__c = 1));
        }
        insert people;
        List<Application__c> apps = new List<Application__c>();
        for (Candidate__c c : people) {
            apps.add(new Application__c(Job_Opening__c = job.Id, Candidate__c = c.Id));
        }
        Test.startTest();
        insert apps;
        Test.stopTest();
        Assert.areEqual(201, [SELECT COUNT() FROM Application__c]);
    }
```

| Code | What it does |
|---|---|
| `new Application__c(Id = app.Id, Stage__c = 'Hired')` | A record with only the Id and the stage to change. |
| `update change;` inside `startTest`/`stopTest` | Moves the application to Hired, which fires the after-update trigger. |
| Query the job again | Reads the job fresh from the database. |
| `Assert.areEqual('Closed', job.Status__c)` | The job must now be Closed. |
| Two loops, then `insert people` and `insert apps` | 200 candidates and 200 applications, with one DML each. |
| `Assert.areEqual(201, [SELECT COUNT() ...])` | 1 from setup plus 200 new means all saved with none wrongly blocked. |

## 13.3 Run and read the results

**Test → New Run → `ApplicationTriggerTest` → Run.** All three tests passed, and the coverage panel shows:

| Class | Coverage | Lines |
|---|---|---|
| `ApplicationTrigger` | 100% | 4/4 |
| `ApplicationTriggerHandler` | 95% | 23/24 |
| `CandidateDuplicates` | 0% | 0/17 |
| Overall | 60% | |

The one uncovered handler line is the `return;` in `closeFilledJobs`, because every test that updates an application moves it to Hired, so `jobIds` is never empty. The overall figure counts the whole org, and the Day 8 class `CandidateDuplicates` has no test yet.

<img width="1118" height="664" alt="Screenshot 2026-12-24 121938" src="https://github.com/user-attachments/assets/40e0d12f-3230-4f62-804d-5df4f6c7266b" />

## 13.4 Problem I hit: "fields being inaccessible"

My first version of `hiringClosesTheJob`, from the task sheet, failed:

```apex
Application__c app = [SELECT Id, Job_Opening__c FROM Application__c LIMIT 1];
app.Stage__c = 'Hired';
update app;
```

**Error:**
```text
System.DmlException: Operation failed due to fields being inaccessible on Sobject Application__c
```

**Finding the real error:** I replaced the update with `Database.update(app, false)` and asserted on `r.getErrors()`. The message then named the field: `getFields=(Job_Opening__c)`.

**Why:** `update` sends every populated field on the record, so the Job Opening field went along with Stage. Job Opening is the parent side of the junction object, which doesn't accept it in an update.

**Fix:** update a clean record carrying only the Id and the field to change:

```apex
Application__c change = new Application__c(Id = app.Id, Stage__c = 'Hired');
update change;
```

**Rule I learned:** query what I need to read, but update a new object with just the Id and the fields I want to change.

---

## What I built
- A test class with shared test data in **`@TestSetup`**
- **One test per rule**: blocking duplicates and closing the job on Hired
- A **200-record bulk test** that checks all 201 applications save
- **100% coverage** on the trigger and **95%** on the handler

## Biggest learning
Coverage is the minimum. Assertions are what prove the code actually does the right thing.

---

## Bonus challenge: break the code on purpose

In the handler, changed the first check from `'Hired'` to `'Offered'` and ran the tests.

**Which test failed:** `hiringClosesTheJob`. The other two still passed.

**Message:**
```text
System.AssertException: Assertion Failed: Expected: Closed, Actual: Open
```

**Why:** with 'Offered', hiring no longer triggers the job closing, so the job stays Open. The test caught the break.

Coverage dropped as well: the handler went to **79% (19/24)** and the overall figure to **51%**, because the lines that build and update the job never ran.

<img width="1118" height="662" alt="Screenshot 2026-12-24 121809" src="https://github.com/user-attachments/assets/30a7c090-11f8-474b-b644-1def31058504" />

Then I changed it back to `'Hired'`, and the next run passed all three tests again.

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| `@IsTest` | Marks a test class or method |
| `@TestSetup` | Shared test data, created once and fresh for each test |
| Test isolation | Tests don't see real data, and their data is rolled back |
| `Assert.areEqual` / `isTrue` / `isFalse` | The checks that prove the result |
| `Test.startTest` / `stopTest` | Fresh limits around the code under test |
| `Database.insert(x, false)` | Returns the result instead of throwing, useful for testing failures |
| Update rule | Update a new object with only the Id and the changed fields |
| 75% | The coverage needed to deploy |

## Interview questions

**Q1. How do you test a trigger?**

I create test data in `@TestSetup`, write one test per rule, add a 200-record bulk test, and use Assert to check the result.

**Q2. What does `@TestSetup` do?**

It creates test data once, and every test method then starts with a fresh copy of that data.

**Q3. Does a test change real data in the org?**

No. Tests can't see the org's records by default, and everything they create is rolled back.

**Q4. What do `Test.startTest()` and `Test.stopTest()` do?**

They wrap the code being tested and give it a fresh set of governor limits, so the test measures only that code.

**Q5. Is 75% coverage enough to call the code tested?**

No. It's the deployment minimum. Assertions are what prove the logic works.

**Q6. How do you test that an insert is blocked?**

Use `Database.insert(record, false)`, assert that `isSuccess()` is false, and check the error message.

**Q7. How do you see the real error behind a DML exception?**

Use `Database.update(record, false)` and read `getErrors()`, which names the field and the status code.

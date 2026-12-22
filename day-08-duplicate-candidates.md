# Day 8: Duplicate Candidates

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Project:** TalentBridge Recruitment App
**Day 8 of 30 · Week 2: Core Apex**

## Goal of the day
Find the same person entered twice. The client brief: *"Recruiters keep adding the same candidate twice, sometimes with the email in capitals. We call people twice and look unprofessional."* I wrote a reusable Apex class that groups candidates by email and lists the duplicates.

---

# Part 1: Concepts I learned

## 1. Collections in Apex

| Collection | What it is | Example in my code |
|---|---|---|
| **List** | An ordered group of values, duplicates allowed | `List<Candidate__c>` |
| **Set** | A group of values with **no duplicates** and no order | `Set<String>` of duplicate emails |
| **Map** | Key and value pairs, found by key | `Map<String, List<Candidate__c>>` grouping candidates by email |

## 2. Grouping with a Map
A Map can group records by a key. Here the key is the cleaned-up email, and the value is the list of candidates who have it. An email with more than one candidate in its list is a duplicate.

**Example of grouping:**

| Candidate | Email typed | Key used |
|---|---|---|
| Priya Sharma | priya.sharma@example.com | priya.sharma@example.com |
| Priya S | PRIYA.SHARMA@EXAMPLE.COM | priya.sharma@example.com |
| Rahul Verma | rahul@example.com | rahul@example.com |

Priya's key now holds two candidates, so she is reported as a duplicate.

## 3. Cleaning the key
- `trim()` removes spaces at the start and end.
- `toLowerCase()` makes every letter lowercase.

Together they make `PRIYA@x.com` and ` priya@x.com ` the same key.

## 4. Useful methods

| Method | Purpose |
|---|---|
| `String.isBlank(value)` | True if the value is null, empty or only spaces |
| `map.containsKey(key)` | True if the Map already has that key |
| `map.put(key, value)` | Adds a key and its value |
| `map.get(key)` | Gets the value for a key |
| `map.keySet()` | Gets all the keys, as a Set |
| `set.add(value)` | Adds a value to the Set |

## 5. Class keywords

| Keyword | Meaning |
|---|---|
| `public` | The class can be used from other code |
| `with sharing` | Respects the user's record-sharing rules |
| `static` | The method can be called without creating an object, like `CandidateDuplicates.byEmail(...)` |

## 6. Important navigation paths

| Task | Navigation |
|---|---|
| Create a class | Developer Console → File → New → Apex Class |
| Save and compile | Ctrl + S, then check the Problems tab |
| Run code | Debug → Open Execute Anonymous Window |
| Alternative way to create a class | Setup → Apex Classes → New |

---

# Part 2: Practical steps

## 8.1 Make a duplicate

1. Went to the **Candidates** tab → **New**.
2. Created a candidate named **Priya S**, with Priya Sharma's email typed in **capitals**: `PRIYA.SHARMA@EXAMPLE.COM`.
3. Saved. Salesforce allowed it, because Email isn't a unique field.

The Candidates list now shows both **Priya S** and **Priya Sharma** (selected in the screenshot below):

<img width="1117" height="602" alt="Screenshot 2026-12-19 114011" src="https://github.com/user-attachments/assets/b1c488b2-e8bb-448d-8d7a-b7f566a52a77" />

## 8.2 The class

1. Opened the **Developer Console → File → New → Apex Class** and named it `CandidateDuplicates`.
2. Replaced the starter code with:

```apex
public with sharing class CandidateDuplicates {
 public static Map<String, List<Candidate__c>> byEmail(List<Candidate__c> candidates) {
 Map<String, List<Candidate__c>> groups = new Map<String, List<Candidate__c>>();
 for (Candidate__c c : candidates) {
 if (String.isBlank(c.Email__c)) {
 continue;
 }
 String key = c.Email__c.trim().toLowerCase();
 if (!groups.containsKey(key)) {
 groups.put(key, new List<Candidate__c>());
 }
 groups.get(key).add(c);
 }
 return groups;
 }
 public static Set<String> duplicateEmails(List<Candidate__c> candidates) {
 Set<String> result = new Set<String>();
 Map<String, List<Candidate__c>> groups = byEmail(candidates);
 for (String email : groups.keySet()) {
 if (groups.get(email).size() > 1) {
 result.add(email);
 }
 }
 return result;
 }
}
```

3. Saved it. The **Problems** tab is empty, so it compiled without errors.

<img width="754" height="650" alt="Screenshot 2026-12-19 115715" src="https://github.com/user-attachments/assets/f37d52c9-e7c1-4a33-84c0-06c36f868726" />

### How the class works

| Code | What it does |
|---|---|
| `byEmail(List<Candidate__c> candidates)` | A method that takes a list of candidates and returns them grouped by email. |
| `Map<String, List<Candidate__c>> groups = new Map<...>();` | Creates an empty Map to hold the groups. |
| `for (Candidate__c c : candidates)` | Looks at each candidate in turn. |
| `if (String.isBlank(c.Email__c)) { continue; }` | Skips candidates with no email. |
| `String key = c.Email__c.trim().toLowerCase();` | Cleans the email to make the key. |
| `if (!groups.containsKey(key)) { groups.put(key, new List<Candidate__c>()); }` | Creates a new list the first time an email appears. |
| `groups.get(key).add(c);` | Adds the candidate to that email's list. |
| `return groups;` | Returns the finished Map. |
| `duplicateEmails(...)` | A second method that finds which emails are duplicated. |
| `Set<String> result = new Set<String>();` | A Set to collect the duplicate emails, with no repeats. |
| `Map<...> groups = byEmail(candidates);` | Reuses the first method to group the candidates. |
| `for (String email : groups.keySet())` | Loops through every email key. |
| `if (groups.get(email).size() > 1) { result.add(email); }` | If an email has 2 or more candidates, it's a duplicate. |
| `return result;` | Returns the Set of duplicate emails. |

## 8.3 Run it

Opened **Debug → Open Execute Anonymous Window**, ticked **Open Log**, and ran:

```apex
List<Candidate__c> everyone = [SELECT Id, Name, Email__c FROM Candidate__c];
System.debug(CandidateDuplicates.duplicateEmails(everyone));
```

| Line | What it does |
|---|---|
| `[SELECT Id, Name, Email__c FROM Candidate__c]` | Queries every candidate. |
| `CandidateDuplicates.duplicateEmails(everyone)` | Calls my class on that list. |
| `System.debug(...)` | Writes the result to the log. |

With **Debug Only** ticked, the log shows Priya's email **once**, in lowercase:

```text
{priya.sharma@example.com}
```

<img width="752" height="652" alt="Screenshot 2026-12-19 115537" src="https://github.com/user-attachments/assets/ae6652c1-f47b-4445-b98d-789494678835" />

### Clean up
Deleted **Priya S** afterwards, because Day 10 needs unique emails.

---

## What I built
- A reusable Apex class, **CandidateDuplicates**, with two methods
- A **Map** that groups candidates by cleaned-up email
- A **Set** that returns each duplicate email once
- A test using a duplicate candidate whose email was typed in capitals

## Biggest learning
A Map groups records by a key, and a Set keeps each duplicate value only once.

---

## Bonus challenge: why `toLowerCase()` and `trim()`, and why a Set?

**Why `toLowerCase()` and `trim()`?** They clean each email before it's used as the Map key, so capitals and stray spaces don't hide duplicates.

**Why does `duplicateEmails` return a Set, not a List?** A Set stores each value only once, so every duplicate email is reported once however many copies exist.

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| List | Ordered, duplicates allowed |
| Set | No duplicates |
| Map | Key and value pairs |
| Grouping | Map from a key to a list of records |
| `trim()` | Removes spaces at the ends |
| `toLowerCase()` | Makes every letter lowercase |
| `containsKey` / `put` / `get` | Check, add and read Map entries |
| `static` method | Called without creating an object |

## Interview questions

**Q1. When would you use a Map instead of a List?**

When I need to group or look up records by a key. Today I grouped candidates by email.

**Q2. What is the difference between a List and a Set?**

A List keeps order and allows duplicates. A Set holds each value only once, with no order.

**Q3. Why did the method clean the email before using it as a key?**

So emails that differ only in capitals or spaces are treated as the same address.

**Q4. Why does `duplicateEmails` return a Set?**

Each duplicate email should appear once, however many copies exist.

**Q5. What does a `static` method mean?**

It can be called directly on the class, such as `CandidateDuplicates.duplicateEmails(...)`, without creating an object.

**Q6. How do you check whether a Map already has a key?**

With `map.containsKey(key)`.

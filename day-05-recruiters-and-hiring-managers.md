# Day 5: Recruiters and Hiring Managers

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Week 1:** Platform Basics · Day 5 of 30
**Project:** TalentBridge Recruitment App

## Goal of the day
Control who can see and change what. The client brief: *"Our clients' hiring managers will log in to see applications for their jobs. They may look, but only our recruiters may move an application to another Stage."* I used field-level security and permission sets, then tested as a real user.

---

# Part 1: Concepts I learned

## 1. What is a Profile?
A Profile is the base set of permissions given to every user. Each user has exactly one profile. The Hiring Manager uses the **Standard User** profile.

## 2. What is a Permission Set?
A Permission Set is a collection of extra permissions that can be assigned to any user, on top of their profile. Permission sets only **add** access, and one user can have many of them.

## 3. What is Field-Level Security?
Field-Level Security (FLS) controls whether a profile or permission set can see or edit a particular field.

| Setting | Meaning |
|---|---|
| Visible | The user can see the field |
| Read-Only | The user can see the field but can't change it |
| Edit Access (permission set) | The user can change the field |

## 4. Object permissions

| Permission | Allows |
|---|---|
| Read | Viewing records |
| Create | Creating new records |
| Edit | Changing existing records |

## 5. How my two permission sets differ

| Permission set | Job Opening, Candidate, Application | Application's Stage field |
|---|---|---|
| TB Hiring Manager | Read | Read only (from the profile's field-level security) |
| TB Recruiter | Read, Create and Edit | Edit Access |

## 6. How access combines
The profile sets the starting point, and permission sets add to it. So Stage is read-only for the Standard User profile, and becomes editable when **TB Recruiter** is assigned, because a permission set's Edit Access overrides the read-only setting.

## 7. Login as a user
Administrators can log in as another user to test what that user sees, without knowing their password. A banner at the top shows who I'm logged in as, with a link to log out.

## 8. Important navigation paths

| Task | Navigation |
|---|---|
| Create a user | Setup → Users → Users → New User |
| Set field-level security | Object Manager → Application → Fields & Relationships → Stage → Set Field-Level Security |
| Create a permission set | Setup → Permission Sets → New |
| Assign a permission set | Permission set → Manage Assignments → Add Assignments |
| Log in as a user | Setup → Users → Users → Login |
| Allow admin login | Setup → Login Access Policies |

---

# Part 2: Practical steps

## 5.1 A Hiring Manager user

1. Went to **Setup → Users → Users → New User**.
2. Filled in:
   - **First Name:** Hiring, **Last Name:** Manager
   - **Email:** my own email, so I could activate the user
   - **Username:** a unique name ending in `@sf30.dev`
   - **User License:** Salesforce
   - **Profile:** Standard User
3. Clicked **Save**.

Developer Edition orgs have only a couple of full licenses, so I created just this one user.

The Users list now shows **Manager, Hiring** with the **Standard User** profile, and the user is active.

<img width="1119" height="594" alt="Screenshot 2026-12-16 205330" src="https://github.com/user-attachments/assets/6ed9ed6a-5bd2-4830-8666-98d5e6ddbeed" />

## 5.2 Stage is read-only

### Field-level security
1. Went to **Object Manager → Application → Fields & Relationships → Stage → Set Field-Level Security**.
2. On the **Standard User** row, ticked **Visible** and **Read-Only**.
3. Clicked **Save**.

### Permission set: TB Hiring Manager
1. Went to **Setup → Permission Sets → New**.
2. Set **Label** to `TB Hiring Manager` and left the license as none, then saved.
3. Opened **Object Settings** and, for **Job Openings**, **Candidates** and **Applications**, clicked **Edit**, ticked **Read** and made the tab **Available**.
4. Assigned the set to the user under **Manage Assignments → Add Assignments**.

### Test as the user
1. Went to **Setup → Users → Users** and clicked **Login** next to the Hiring Manager.
2. Opened **Applications → APP-0001**.
3. The banner says **Logged in as Hiring Manager**, the Application opens, and the **Stage** field has **no pencil icon**, so it can't be edited.

<img width="1118" height="601" alt="Screenshot 2026-12-16 205703" src="https://github.com/user-attachments/assets/0d2b66ca-96d9-4d75-950f-6c592bdc54a6" />

## 5.3 The recruiter permission set

### Permission set: TB Recruiter
1. Created a permission set named `TB Recruiter`.
2. In **Object Settings**, gave **Read, Create and Edit** on Job Openings, Candidates and Applications, with the tabs available.
3. In **Application**'s settings, ticked **Edit Access** on the **Stage** field.

### Test as the user again
1. Assigned **TB Recruiter** to the Hiring Manager.
2. Logged in as the user again and opened **APP-0001**.
3. **Stage** now has a **pencil icon**, so it is editable.

<img width="1119" height="599" alt="Screenshot 2026-12-16 210931" src="https://github.com/user-attachments/assets/a2cfab8f-bbad-42b9-a3c5-2e21868e7bf1" />

### Clean up
Logged out of the test user and removed **TB Recruiter** from the Hiring Manager under **TB Recruiter → Manage Assignments → Remove Assignments**, because this user is a hiring manager.

### Result

| Permission sets assigned | Can Stage be edited? |
|---|---|
| TB Hiring Manager only | No, read-only |
| TB Hiring Manager and TB Recruiter | Yes, editable |

---

## What I built
- A **Hiring Manager** test user on the Standard User profile
- **Read-only Stage** using field-level security
- Permission sets **TB Hiring Manager** (read) and **TB Recruiter** (read, create, edit and Stage edit access)
- A tested before-and-after, by logging in as the user

## Biggest learning
Permission sets add access on top of a profile, so I can grant more without creating new profiles.

---

## Bonus challenge: log in as any user
**No Login link next to the user?** The page that lets administrators log in as any user is **Login Access Policies** (Setup → Quick Find → Login Access Policies). Tick **Administrators Can Log in as Any User** and save, and the **Login** link appears next to each user.

**Why do companies prefer permission sets over many profiles?** Permission sets add access in small, reusable pieces, so companies can use one basic profile and avoid creating a separate profile for every job role.

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| Profile | Base permissions, one per user |
| Permission Set | Extra permissions, many per user, only adds access |
| Field-Level Security | Controls whether a field is visible or editable |
| Read-Only | Visible but can't be changed |
| Edit Access | Permission to change a field |
| Login as user | Admin tests what a user sees |
| Login Access Policies | The setting that enables admin login |

## Interview questions

**Q1. What is the difference between a profile and a permission set?**

A profile is the base set of permissions that every user has exactly one of. A permission set adds extra permissions on top, and a user can have many.

**Q2. What is field-level security?**

A setting that controls whether users can see or edit a specific field.

**Q3. How did you make a field read-only for some users but editable for others?**

I made Stage read-only on the Standard User profile with field-level security, and gave Edit Access on that field in a permission set (TB Recruiter) for the people who need it.

**Q4. Why use permission sets instead of many profiles?**

Permission sets are small and reusable, so one basic profile plus permission sets is easier to manage than a separate profile for every role.

**Q5. How do you test what a user can see?**

By using Login on the Users page to log in as that user, as long as administrators are allowed to log in as any user.

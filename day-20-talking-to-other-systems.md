# Day 20: Talking to Other Systems

**Challenge:** PermiesIntelli Salesforce 30-Day Challenge
**Project:** TalentBridge Recruitment App
**Day 20 of 30 · Week 3: Real-World Apex**

## Goal of the day
The client brief: *"Candidates give us a PIN code but often mistype their city. Look the city and state up from the PIN code."*

India Post data is available from a free public web service. I built a **PinCodeService** class that sends an HTTP request, reads the JSON answer and returns the city and state, then used it to fill in a candidate. I also tested it **without the internet**, using a mock.

---

# Part 1: Concepts I learned

## 1. Callout basics

| Term | Meaning |
|---|---|
| Callout | My Apex code calling an outside web service over HTTP |
| Endpoint | The web address that is called |
| `HttpRequest` | The request I build: address, method (GET) and timeout |
| `Http().send(req)` | Sends the request and returns an `HttpResponse` |
| `HttpResponse` | The answer: status code (200 = OK) and body (the text) |
| JSON | The text format most web services answer in |
| `JSON.deserializeUntyped` | Turns JSON text into Apex objects without a matching class |
| Remote Site Setting | Setup list of outside sites Salesforce is allowed to call |
| Mock (`HttpCalloutMock`) | A fake service used in tests that returns a fixed answer |

## 2. Reading JSON in Apex

`deserializeUntyped` returns `Object`, so each level is cast by hand:

| JSON piece | Apex type |
|---|---|
| `[ ... ]` (a list) | `List<Object>` |
| `{ ... }` (an object) | `Map<String, Object>` |
| `"text"` | `String` |

## 3. Callout rules

| Rule | Why |
|---|---|
| The site must be in Remote Site Settings | Salesforce blocks any other address |
| No callout after unsaved DML in the same transaction | Salesforce refuses with an "uncommitted work pending" error |
| Tests may not call real services | They must use a mock |
| A callout can't run directly in a trigger | Use async Apex (Day 18) that allows callouts |
| Limits | 100 callouts per transaction, 120 seconds in total |

## 4. Important navigation paths

| Task | Navigation |
|---|---|
| Add a field | Setup → Object Manager → Candidate → Fields & Relationships → New |
| Allow a site | Setup → Remote Site Settings → New |
| Create a class | Developer Console → File → New → Apex Class |
| Run a test | Developer Console → Test → New Run |

---

# Part 2: Practical steps

## 20.1 Allow the call

### Three new fields on Candidate

| Field Label | Type | API name |
|---|---|---|
| PIN Code | Text(6) | `PIN_Code__c` |
| City | Text(80) | `City__c` |
| State | Text(80) | `State__c` |

The Fields & Relationships page shows them next to Phone, Profile Score and Total Experience:

<img width="1119" height="599" alt="Screenshot 2026-12-31 121221" src="https://github.com/user-attachments/assets/0ed0dd07-b00e-4a32-9213-f92504e90f63" />

### The Remote Site Setting

| Field | Value |
|---|---|
| Remote Site Name | PostalPinCode |
| Remote Site URL | `https://api.postalpincode.in` |
| Active | ticked |

Without this setting, every call fails with *Unauthorized endpoint*.

<img width="1118" height="600" alt="Screenshot 2026-12-31 121239" src="https://github.com/user-attachments/assets/263f2998-b712-48d6-bcef-c894128bf66a" />

## 20.2 The service

```apex
public with sharing class PinCodeService {
    public class PinCodeException extends Exception {}

    public static Map<String, String> lookup(String pinCode) {
        HttpRequest req = new HttpRequest();
        req.setEndpoint('https://api.postalpincode.in/pincode/'
            + EncodingUtil.urlEncode(pinCode, 'UTF-8'));
        req.setMethod('GET');
        req.setTimeout(10000);
        HttpResponse res = new Http().send(req);
        if (res.getStatusCode() != 200) {
            throw new PinCodeException('PIN service returned ' + res.getStatusCode());
        }
        List<Object> body = (List<Object>) JSON.deserializeUntyped(res.getBody());
        Map<String, Object> first = (Map<String, Object>) body[0];
        List<Object> offices = (List<Object>) first.get('PostOffice');
        if (offices == null || offices.isEmpty()) {
            throw new PinCodeException('Unknown PIN code: ' + pinCode);
        }
        Map<String, Object> office = (Map<String, Object>) offices[0];
        return new Map<String, String>{
            'city' => (String) office.get('District'),
            'state' => (String) office.get('State')
        };
    }
}
```

| Code | What it does |
|---|---|
| `public class PinCodeException extends Exception {}` | My own error type for this service (the Day 16 pattern). |
| `lookup(String pinCode)` | Takes a PIN code and returns a Map with `city` and `state`. |
| `new HttpRequest()` | Builds an empty request. |
| `setEndpoint(...)` | The address: the service plus the PIN code. |
| `EncodingUtil.urlEncode(pinCode, 'UTF-8')` | Makes the PIN code safe to put in a web address. |
| `setMethod('GET')` | GET means "read data". |
| `setTimeout(10000)` | Give up after 10,000 milliseconds (10 seconds). |
| `new Http().send(req)` | Sends the request and waits for the answer. |
| `res.getStatusCode() != 200` | Anything other than 200 means the service had a problem. |
| `throw new PinCodeException(...)` | Reports a clear error instead of a confusing crash. |
| `JSON.deserializeUntyped(res.getBody())` | Turns the JSON text into Apex objects. |
| `(List<Object>)` ... `body[0]` | The answer is a list, so I take its first item. |
| `first.get('PostOffice')` | The list of post offices for this PIN code. |
| `offices == null \|\| offices.isEmpty()` | Handles a PIN code the service doesn't know. |
| `offices[0]` | Uses the first post office. |
| `office.get('District')` / `get('State')` | The district (used as the city) and the state. |
| `new Map<String, String>{ 'city' => ..., 'state' => ... }` | Returns the two values together. |

<img width="1119" height="625" alt="Screenshot 2026-12-31 121301" src="https://github.com/user-attachments/assets/f63b7641-8309-4715-930a-0218c050ffbd" />

### Try it

```apex
System.debug(PinCodeService.lookup('500081'));
```

**Result:**
```text
DEBUG|{city=Hyderabad, state=Telangana}
```

<img width="1118" height="622" alt="Screenshot 2026-12-31 121403" src="https://github.com/user-attachments/assets/4be3e71c-5ee2-4288-a595-2f8a77ce2afc" />

### Fill in a candidate from the result

```apex
Map<String, String> place = PinCodeService.lookup('500081');
Candidate__c cand = [SELECT Id FROM Candidate__c WHERE Name = 'Aditya' LIMIT 1];
cand.PIN_Code__c = '500081';
cand.City__c = place.get('city');
cand.State__c = place.get('state');
update cand;
```

| Line | What it does |
|---|---|
| `PinCodeService.lookup('500081')` | The callout, before any DML. |
| `SELECT Id FROM Candidate__c ...` | A query is fine before a callout. Only unsaved changes cause the error. |
| `cand.PIN_Code__c = ...` / `City__c` / `State__c` | Fills in the three fields from the result. |
| `update cand;` | Saves them, as the last step. |

**Why the order matters:** if I saved anything first and called the service after, Salesforce would refuse the callout with *"You have uncommitted work pending"*.

**Result:** the Candidate **Aditya** now shows PIN Code `500081`, City `Hyderabad` and State `Telangana`.

<img width="1119" height="601" alt="Screenshot 2026-12-31 121749" src="https://github.com/user-attachments/assets/efcf267f-75ba-40e8-85e6-8a03734cf655" />

## 20.3 Test without the internet

Tests are not allowed to call real services, so a mock class pretends to be the service and returns a fixed answer.

```apex
@IsTest
private class PinCodeServiceTest {
    private class Mock implements HttpCalloutMock {
        private final Integer status;
        private final String body;
        public Mock(Integer status, String body) {
            this.status = status;
            this.body = body;
        }
        public HttpResponse respond(HttpRequest req) {
            HttpResponse res = new HttpResponse();
            res.setStatusCode(status);
            res.setBody(body);
            return res;
        }
    }

    @IsTest
    static void returnsCityAndState() {
        Test.setMock(HttpCalloutMock.class, new Mock(200,
            '[{"Status":"Success","PostOffice":[{"District":"Hyderabad","State":"Telangana"}]}]'));
        Map<String, String> place = PinCodeService.lookup('500081');
        Assert.areEqual('Hyderabad', place.get('city'));
        Assert.areEqual('Telangana', place.get('state'));
    }
}
```

| Code | What it does |
|---|---|
| `private class Mock implements HttpCalloutMock` | A fake service, inside the test class. |
| `Mock(Integer status, String body)` | The mock returns whatever status and body the test gives it, so one mock serves every test. |
| `respond(HttpRequest req)` | Called instead of the real service. |
| `res.setStatusCode(status)` / `setBody(body)` | The fake answer. |
| `Test.setMock(HttpCalloutMock.class, new Mock(200, ...))` | Tells Salesforce to use this mock for any callout in this test. It must come before `lookup(...)`. |
| The JSON string | A fixed answer with the same shape as the real one. |
| `Assert.areEqual('Hyderabad', place.get('city'))` | Proves the JSON was read correctly. |

**Result:** the test run `PinCodeServiceTest` shows `returnsCityAndState` passed, 1 test with 0 failures.

<img width="1119" height="624" alt="Screenshot 2026-12-31 130112" src="https://github.com/user-attachments/assets/3346d24f-ce47-438f-b85f-f7b715c252b5" />

---

## What I built
- **PIN Code, City and State** fields on Candidate
- A **Remote Site Setting** that allows `https://api.postalpincode.in`
- A **`PinCodeService`** class that calls the service and reads the JSON answer
- A candidate filled in from a PIN code, with the callout made before the save
- A **test with `HttpCalloutMock`** that runs without the internet

## Biggest learning
Salesforce can call other systems, but only to allowed sites, only before unsaved changes, and tests must use a mock.

---

## Bonus challenge

### Part 1: more tests for the failure paths

Each failure path gets its own test, using the same mock with a different status and body. Add these two tests inside `PinCodeServiceTest`:

```apex
    @IsTest
    static void unknownPinCodeThrows() {
        Test.setMock(HttpCalloutMock.class, new Mock(200,
            '[{"Status":"Error","PostOffice":null}]'));
        try {
            PinCodeService.lookup('000000');
            Assert.fail('Expected a PinCodeException');
        } catch (PinCodeService.PinCodeException e) {
            Assert.isTrue(e.getMessage().contains('Unknown PIN code'));
        }
    }

    @IsTest
    static void serverErrorThrows() {
        Test.setMock(HttpCalloutMock.class, new Mock(500, 'Server error'));
        try {
            PinCodeService.lookup('500081');
            Assert.fail('Expected a PinCodeException');
        } catch (PinCodeService.PinCodeException e) {
            Assert.isTrue(e.getMessage().contains('500'));
        }
    }
```

| Code | What it does |
|---|---|
| `"PostOffice":null` | The service answers 200 but has no post office for this PIN code. |
| `try { lookup(...); Assert.fail(...); }` | If the call does not throw, `Assert.fail` fails the test. |
| `catch (PinCodeService.PinCodeException e)` | The exception class lives inside `PinCodeService`, so it is written with the class name in front. |
| `e.getMessage().contains('Unknown PIN code')` | Proves it is the right error. |
| `new Mock(500, 'Server error')` | Pretends the service is down, to test the status code check. |

### Part 2: Named Credentials vs Remote Site Settings

| | Remote Site Setting | Named Credential |
|---|---|---|
| What it stores | Just the address that is allowed | The address and how to log in (password, key, token or OAuth) |
| Secrets | A key or password must be put in code or a setting, where developers can read it | Stored by Salesforce and added to the request automatically |
| Callout address | The full URL, written in code | `callout:Name/path`, so the code holds no host or key |
| Changing a key | Edit code and deploy | An admin updates it in Setup, with no deployment |
| Sandbox vs production | Different values written into code | Each org has its own credential under the same name |

**Why Named Credentials are better for services that need a password or key:**
1. The secret is never in the code, in version control or in debug logs.
2. Salesforce adds the authentication to the request.
3. Rotating a key is a Setup change, not a deployment.
4. The same code works in every org, because only the credential differs.

The PIN code service is free and needs no login, so a Remote Site Setting is enough today.

---

# Part 3: Quick revision

| Term | Remember |
|---|---|
| Callout | `new Http().send(req)` returns an `HttpResponse` |
| Remote Site Setting | The host name only, such as `https://api.postalpincode.in`, and Active ticked |
| Status code | 200 means OK. Anything else should throw a clear error. |
| `JSON.deserializeUntyped` | Lists become `List<Object>`, objects become `Map<String, Object>` |
| Callout before DML | A callout after unsaved changes is refused |
| `Test.setMock` | Comes before the call, because tests can't call real services |
| `HttpCalloutMock` | `respond(HttpRequest)` returns a fixed `HttpResponse` |
| One test per failure | Success, unknown PIN code and server error |
| Named Credential | Keeps the address and the login out of the code |

## Interview questions

**Q1. How does Apex call an external web service?**

It builds an `HttpRequest` (endpoint, method, timeout), sends it with `new Http().send(req)`, and reads the `HttpResponse` status code and body. The site must be allowed first, in a Remote Site Setting or a Named Credential.

**Q2. What is a Remote Site Setting?**

A Setup list of outside sites that Apex may call. Salesforce blocks any callout to an address that isn't listed, with an "Unauthorized endpoint" error.

**Q3. How do you read a JSON response in Apex?**

`JSON.deserializeUntyped(body)` turns it into `List<Object>` and `Map<String, Object>` values that I cast level by level. For a fixed shape I could also use a class and `JSON.deserialize`.

**Q4. Why must a callout come before DML in the same transaction?**

Salesforce won't hold a database transaction open while waiting for another system, so it refuses a callout after unsaved changes with "uncommitted work pending". I call the service first and save afterwards.

**Q5. How do you test a callout?**

Tests can't call real services, so I write a class that implements `HttpCalloutMock`, return a fixed `HttpResponse` from `respond`, and register it with `Test.setMock(HttpCalloutMock.class, new Mock(...))` before calling the code.

**Q6. Which tests do you write for an integration?**

One for success and one for each failure: an unknown PIN code and a server error. The same mock class returns a different status and body for each.

**Q7. Why does the code check the status code and `PostOffice`?**

A non-200 status means the service failed, and `PostOffice` can be null for an unknown PIN code. Checking both gives clear errors instead of null reference crashes.

**Q8. Why are Named Credentials better than Remote Site Settings for services with a key?**

They store the address and the login together, add the authentication to the request automatically and keep the key out of the code. An admin can rotate the key in Setup with no deployment.

**Q9. Can you make a callout from a trigger?**

Not directly. The trigger should start async Apex, such as a Queueable that allows callouts (Day 18), and the callout runs from there.

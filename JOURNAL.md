# CoopLedger Business Journal

Week 2, Day 1 – Loops

Journal question: Write down one thing in your chosen business that happens again and again.

In my chosen business, CoopLedger, one thing that happens again and again is recording members' weekly contributions. Every week, members pay their contributions, and the system records how much each member has paid.

We can use a JavaScript loop to repeat this task automatically instead of writing the same code many times.

javascript
const members = ["Ahmad", "Musa", "Abdullahi"];

for (const member of members) {
    console.log(`${member} has paid ₦5,000`);
}



 Week 2 – Functions

Journal question: Name one calculation your chosen business does every day. What would its function be called?

Calculation: Calculating the total contributions collected from members every day.

Function name: `calculateDailyContributions()`

```javascript
function calculateDailyContributions(amount1, amount2, amount3) {
    return amount1 + amount2 + amount3;
}

console.log(calculateDailyContributions(5000, 5000, 5000));






 Week 2 – Arrays and Lists

Journal question: Which lists does your chosen business keep? Name three.

CoopLedger keeps three important lists:

1. Members List – Contains the names and details of all registered members.
2. Contributions List – Contains records of members' contributions and payment amounts.
3. Transactions List – Contains all recorded deposits, withdrawals, and other financial transactions.

javascript
const members = ["Ahmad", "Musa", "Abdullahi"];
const contributions = [5000, 3000, 5000];
const transactions = ["Deposit", "Withdrawal", "Deposit"];

console.log(members);
console.log(contributions);
console.log(transactions);





 Week 2 – Saving Data

Journal question: What must your chosen project remember between restarts? List it.

CoopLedger must remember the following information between restarts:

1. Members' Records – Names, phone numbers, and details of all registered members.
2. Contribution Records – The amount each member contributes and payment dates.
3. Transaction Records – All deposits, withdrawals, and payments.
4. User Accounts – Admin login details and securely stored passwords.
5. Payment History – Records of previous payments and outstanding balances.




 Week 3, Day 2 – Asynchronous JavaScript

Journal question: Which outside services will your chosen project have to wait for?

CoopLedger may need to wait for these outside services to complete certain tasks:

1. Bank or Payment API – To confirm payments and transfers made by members.
2. Email Service – To send payment notifications and reminders.
3. SMS Gateway – To send SMS alerts about contributions and payments.
4. Internet Connection – To communicate with external services and receive their responses.

JavaScript example:

javascript
async function confirmPayment() {
    try {
        console.log("Checking payment...");

        const response = await fetch("https://api.example.com/payment");

        if (!response.ok) {
            throw new Error("Payment service returned an error");
        }

        const data = await response.json();
        console.log("Payment confirmed:", data);
    } catch (error) {
        console.log("Payment failed:", error.message);
    }
}

confirmPayment();






Week 3, Day 3 – TypeScript

Journal question: Which bug from the last two weeks would TypeScript have caught for you?

One bug TypeScript would have caught is entering a text value instead of a number when recording members' contributions. This could cause an incorrect calculation of the total contributions.

JavaScript example (bug):
 
 javascript
function calculateTotal(amount) {
    return amount + 5000;
}

console.log(calculateTotal("2000"));



TypeScript solution:

```typescript
function calculateTotal(amount: number): number {
    return amount + 5000;
}

console.log(calculateTotal("2000"));

TypeScript reports an error because `"2000"` is a string, but the function expects a number.





 Week 4, Day 1 – HTTP and a First Server

Journal question: Write the first five requests your project needs, each as a method and a path.

The first five HTTP requests CoopLedger needs are:

1. GET `/api/members` – Get a list of all registered members.
2. POST `/api/members` – Register a new member.
3. GET `/api/contributions` – View all members' contributions.
4. PATCH `/api/members/:id` – Update a member's information.
5. DELETE `/api/members/:id` – Delete a member's record when deletion is permitted by the system's rules.


Example Express.js code:

```javascript
app.get("/api/members", (req, res) => {
    res.json({ message: "All members" });
});

app.post("/api/members", (req, res) => {
    res.json({ message: "New member registered" });
});

app.patch("/api/members/:id", (req, res) => {
    res.json({ message: "Member updated" });
});

app.delete("/api/members/:id", (req, res) => {
    res.json({ message: "Member deletion request received" });
});
```





Week 4, Day 2 – Routing and CRUD

Journal question: Which of your records should never be deleted? Why?

In CoopLedger, financial records such as members' contributions, deposits, withdrawals, and payment transactions should never be permanently deleted.

Why?

These records are important for financial accountability, tracking payment history, resolving disputes, and generating accurate reports. If a mistake occurs, the record should be corrected or reversed rather than permanently deleted.

Example Express.js code:

```javascript
app.delete("/api/contributions/:id", (req, res) => {
    res.status(403).json({
        message: "Financial records cannot be permanently deleted"
    });
});
```

Explanation: This route prevents users from permanently deleting contribution records. It helps CoopLedger maintain accurate and reliable financial records.

Connection to the lesson: Routing and CRUD operations help manage records. For financial records, the system should preserve the original transaction and use a correction or reversal process when necessary.

# DAY 5 ASSIGNMENT: TECHNICAL WRITING

**Project:** SpendWise – Personal Expense Tracker  
**Student:** Bishara Bare

---

# EXERCISE 1: USER-FACING PROCEDURE

## How to Use SpendWise to Track Your Expenses

### Introduction
SpendWise is a personal finance tool designed to help users manage their money and monitor their daily spending. It allows users to record expenses, check their remaining balance and understand their spending habits.

### Steps to Use SpendWise

**Step 1: Open the Application**

Launch SpendWise on your device to access the dashboard.

**Step 2: Check Your Balance**

View your available balance on the dashboard to understand how much money you have remaining.

**Step 3: Record an Expense**

Enter the amount you have spent and provide a short description of the expense.

**Step 4: Select an Expense Category**

Choose the appropriate category for the expense, such as food, transport or shopping.

**Step 5: Save the Expense**

Submit the information to record your expense.

**Step 6: Review Your Spending**

Check your recorded expenses and remaining balance to understand how you are using your money.

### Important Tips
- Always enter the correct amount.
- Review your expenses regularly.
- Keep your financial records updated.
- Protect your personal financial information.

### Conclusion
SpendWise makes it easier to monitor daily expenses, understand spending habits and make better financial decisions.

---

# EXERCISE 2: API REFERENCE ENTRY

## API Documentation: Add an Expense

### 1. Overview
The Add an Expense API allows users to record new expenses in the SpendWise application. It receives expense details and processes them for storage.

### 2. Endpoint

`POST /api/expenses`

### 3. Description
This endpoint creates a new expense record for a user.

### 4. Request Body

The API accepts the following information:

```json
{
  "amount": 500,
  "description": "Transport",
  "category": "Travel"
}
```

### 5. Parameters

| Parameter | Type | Description |
|---|---|---|
| amount | Number | The amount spent |
| description | String | A short explanation of the expense |
| category | String | The expense category |

### 6. Successful Response

When the expense is successfully recorded, the API may return:

```json
{
  "message": "Expense added successfully",
  "status": 201
}
```

### 7. Error Response

If the information provided is missing or invalid, the API should return an appropriate error message.

Example:

```json
{
  "message": "Invalid expense information",
  "status": 400
}
```

### 8. Important Notes
- The amount must be a valid positive number.
- Required information must be provided.
- Users should only be allowed to access their own expense records.
- The application should validate information before saving it.

### Conclusion
The Add an Expense API helps SpendWise users record their spending and maintain organized financial records.

*Note: This is an illustrative API reference for the assignment, not a claim that this endpoint is already implemented in SpendWise.*

---

# EXERCISE 3: TECHNICAL REPORT

## Technical Report: SpendWise Personal Expense Tracker

### 1. Introduction

SpendWise is a personal expense tracking project designed to help users manage their daily finances. The main purpose of the application is to make it easier for users to record expenses, monitor their available balance and understand their spending patterns.

### 2. Project Objectives

The project aims to:
- Help users record their daily expenses.
- Make it easier to monitor available balances.
- Organize expenses into different categories.
- Encourage responsible financial management.

### 3. System Functionality

SpendWise is designed around several important functions.

**Expense Recording:** Users can enter the amount spent and provide a description of each expense.

**Balance Monitoring:** The application calculates the remaining balance after expenses are recorded.

**Expense Categories:** Expenses can be organized into categories such as food, transport and shopping.

**Spending Review:** Users can review recorded expenses to understand where their money goes.

### 4. Importance of the Application

Managing money can be challenging when expenses are not properly recorded. SpendWise provides a simple way to organize spending information and monitor financial activity.

It can help users become more aware of their spending habits and make informed decisions about their money.

### 5. Conclusion

SpendWise demonstrates how technology can support personal financial management. By providing a simple way to record and review expenses, the project aims to encourage better budgeting habits and responsible spending.

---

# EXERCISE 4: STRUCTURED PEER CRITIQUE

## Peer Review and Constructive Feedback

### Introduction

Peer critique is an important part of technical writing because it allows writers to receive feedback and improve the quality of their work.

### Areas to Review

**1. Clarity**

The writing should be easy to understand. Instructions should be clear and should not confuse the reader.

**2. Organization**

The information should follow a logical order, with appropriate headings and sections.

**3. Accuracy**

Technical information, examples and instructions should be correct.

**4. Language and Grammar**

The writing should use simple, professional language with correct grammar and punctuation.

**5. Suggestions for Improvement**

Writers should receive constructive suggestions that help them improve their work.

### Sample Peer Feedback

The document is well organized and presents information in a way that is easy to follow. The headings make it easier for readers to identify different sections.

One area that could be improved is the inclusion of more practical examples to help readers understand the instructions. Some technical terms could also be explained in simpler language.

Overall, the document communicates its main ideas clearly. With a few improvements to the examples and explanations, it could become even more effective.

### Conclusion

Peer critique helps writers identify weaknesses, improve their communication skills and produce better technical documents. Feedback should always be respectful, specific and constructive.

---

# OVERALL CONCLUSION

Technical writing is an important skill in software development because it helps people understand how systems work and how to use them.

Through these exercises, I have practised writing user instructions, preparing API documentation, developing a technical report and providing constructive feedback.

These activities have helped me understand the importance of clarity, accuracy and organization when communicating technical information.
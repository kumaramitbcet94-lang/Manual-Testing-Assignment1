
 Manual Testing Assignment – Firefly III

 1. Project Overview

- Application Name: Firefly III
- Application URL: https://demo.firefly-iii.org/
- Application Type: Personal Finance Management
- Module Under Test: Transfer Funds
- Testing Type: Manual Testing
- Test Design Techniques:
  - Positive Testing
  - Negative Testing
  - Boundary Value Testing
  - Functional Testing

 2. Objective

The objective of this test suite is to validate the Transfer Funds
functionality of Firefly III.

The testing verifies whether users can successfully transfer money
between two different financial accounts and whether the application
handles invalid inputs, missing fields, incorrect amounts and
unauthorized access appropriately.

3. Preconditions

1. Firefly III application should be accessible.
2. User should have valid login credentials.
3. User should be logged into the application.
4. At least two different financial accounts should be available.
5. User should have permission to create transfers.

4. Test Cases

TC_001 – Verify successful fund transfer

Test Description:**
Verify that a user can successfully transfer money between two different accounts.

Test Steps:
1. Open the Firefly III application.
2. Log in using valid credentials.
3. Navigate to Transactions.
4. Select Transfer.
5. Select Credit card in USD as the source account.
6. Select Checking Account as the destination account.
7. Enter transaction amount as $23.
8. Enter description as Groceries.
9. Select a valid transaction date.
10. Click Submit.

Expected Result:
The transfer should be created successfully.
The application should display a success message and show the
source account, destination account and transferred amount.

Priority: High

Test Type: Positive


 TC_002 – Verify transfer with different source and destination accounts

Test Description:
Verify that users can transfer funds between two different valid financial accounts.

Test Steps:
1. Log in to the application.
2. Navigate to the Transfer Funds page.
3. Select a valid source account.
4. Select a different destination account.
5. Enter a valid transfer amount.
6. Enter the transaction description.
7. Click Submit.

Expected Result:
The application should successfully process the transfer and
display the correct source and destination accounts.

Priority: High

Test Type: Positive


 TC_003 – Verify transfer using the same source and destination account

Test Description:
Verify that the application prevents transfers between the same account.

Test Steps:
1. Log in to the application.
2. Navigate to the Transfer Funds page.
3. Select Credit card in USD as the source account.
4. Select Credit card in USD as the destination account.
5. Enter a valid amount.
6. Click Submit.

Expected Result:
The application should display a validation message:
"Source and destination are the same."

The transfer should not be created.

Priority: High

Test Type:Negative


TC_004 – Verify transfer without entering an amount

Test Description:
Verify that the application displays validation when the amount field is empty.

Steps:
1. Log in to the application.
2. Navigate to the Transfer Funds page.
3. Select a valid source account.
4. Select a different destination account.
5. Leave the amount field empty.
6. Enter other required details.
7. Click Submit.

Expected Result:
The application should display an appropriate validation message
and should not create the transfer.

Priority:High

Test Type: Negative


 TC_005 – Verify transfer with a negative amount

Test Description:
Verify that the application does not accept a negative transfer amount.

Test Steps:
1. Log in to the application.
2. Navigate to the Transfer Funds page.
3. Select valid source and destination accounts.
4. Enter -100 in the amount field.
5. Fill in other required details.
6. Click Submit.

Expected Result:
The application should reject the negative amount and display
an appropriate validation message.

Priority:High

Test Type:Negative / Boundary Value


TC_006 – Verify transfer with a zero amount

Test Description:
Verify that the application handles a zero-value transfer correctly.

Test Steps:
1. Log in to the application.
2. Navigate to the Transfer Funds page.
3. Select valid source and destination accounts.
4. Enter 0 in the amount field.
5. Fill in other required details.
6. Click Submit.

Expected Result:
The application should prevent the zero-value transfer
and display an appropriate validation message.

Priority: High

Test Type: Boundary Value


TC_007 – Verify transfer without selecting source or destination account

Test Description:
Verify that the application validates mandatory source and destination account fields.

Steps:
1. Log in to the application.
2. Navigate to the Transfer Funds page.
3. Leave the source account unselected.
4. Leave the destination account unselected.
5. Enter a valid transfer amount.
6. Click Submit.

Expected Result:
The application should display appropriate validation messages
for the missing mandatory account fields.
The transfer should not be created.

Priority: High

Test Type:Negative


TC_008 – Verify unauthorized access to the Transfer Funds page

Test Description:
Verify that an unauthenticated user cannot access the Transfer Funds functionality.

Steps:
1. Log in to the Firefly III application.
2. Open the Transfer Funds page.
3. Copy the page URL.
4. Log out from the application.
5. Open a new private browser window.
6. Paste the copied Transfer Funds URL.
7. Press Enter.

Expected Result:
The application should redirect the user to the login page
or deny access to the Transfer Funds functionality.
An unauthenticated user should not be able to create a transfer.

Priority: High

Test Type: Negative / Security









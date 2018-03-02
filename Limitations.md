# Limitation for String size

Most of the fields with a string data type have a limit of **255** characters. There are a few exceptions (this list is not exhaustive):

- Client address: 65,535
- Estimate notes: 65,535
- EstimateLineItem description: 65,535
- EstimateMessage body: 16,777,215
- Expense notes: 16,777,215
- Invoice notes: 65,535
- InvoiceLineItem description: 65,535
- InvoiceMessage body: 16,777,215
- InvoicePayment notes: 16,777,215
- Project notes: 65,535
- TimeEntry notes: 16,777,215

These are also documented in the Javadocs. Source: Harvest support ticket, 1.3.2018


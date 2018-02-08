1 stands in for an object id

[RO] means the endpoint is read only, there are no changes allowed
```
/clients
/contacts
/company [RO]

/invoices
/invoices/1/messages
/invoices/1/payments
/invoice_item_categories

/estimates
/estimates/1/messages
/estimate_item_categories

/expenses
/expense_categories

/tasks
/time_entries

/projects
/projects/1/user_assignments
/projects/1/task_assignments

/roles

/users
/users/1/project_assignments [RO]
```
HBM allows you to Invoice your Jobs either at the end of a job or as the Job progresses.

NOTE: this is a work in progress.

# Billing Model
HMB supports both Fixed Price and Time and Materials billing.

* Fixed Price - the Job is billed to the customer for a pre-agreed fixed price.
* Time and Materials (T&M) - the Job is billed at an agreed hourly rate plus the cost of materials.

When creating a Job you choose the Billing Model.

When creating Tasks within a Job they inherit the Job's billing model however you can alter the billing model on a per Task basis.

# Configure Billing
The System screen allows you to set default Hourly rates and Callout rates for Jobs billed as T&M.

You can override the default rates via the Customer Screen and then again at the Job level.

# Time and Material Billing (T&M)
For T&M billing you track you time by creating Time Entries within a Task.
For Materials you add checklist items to the task and mark them as `Materials - buy` or `Tools - buy`.

With T&M billing you can progressively bill the customer by creating an invoice at any time.
Work done and materials marked as completed will be added to the invoice.

Before the invoice is generated you have the opportunity to edit what tasks and materials are included.

When you generate a 'final' invoice all non-invoices time and materials are included.



# Fixed Price

invoice line group

Add each invoice line to a group so we can display materials in a group associated with a task.

We want to order everything associated with a task under that task
 - can we control this in xero - probably just by controling the order we insert the invoice lines.

We need to check if we have any incomplete materials - those that are marked as a purchase need to have a $ value attributed.



Where do we place the fixed price cost
 - I think on the task as this lets us build up the price rather than having to calculate it.


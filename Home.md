# HMB

HMB (hold my beer - I'm a handyman) is an app designed for a single handyman to run their business.

HMB supports the following:
* customer database
* supplier database
* job management
* timekeeping
* shopping list
* global shopping list
* job invoicing

## Features

HMB supports the following features:
* customer database including multiple contacts and sites.
* supplier database
* job management
* time keeping
* globally shopping list built from job/task based checklists.
* basic job invoicing
* quoting (coming)
* click to dial 
* click to email
* click to text (coming)

# Overview

HMB is based around Jobs. 
A Job represents work for a customer at a specific site.

Within a Job you create the set of Tasks that make up the parts of a Job.
Time tracking and costings are done against a task.

Each Task can have a checklist associated with it. Items in the checklist that
are marked as 'need to be purchased' will be added to the global shopping list
and will appear on the Job invoice.

The global shopping list is a list of all items that need to be purchased.

## invoicing
You can either progressively invoice for work done or wait until the task/job is complete.

Invoicing is very basic and you still need an external accounting package.

Currently HMB supports Xero and is able to upload an invoice directly into Xero (WIP).

# Getting started
When you first launch HMB the 'Setup Wizard' will automatically launch.

If you are uncertain about any field just leave it blank for now but fill in as much business information as you can.

You can re-run the Setup Wizard at any time from the System | Setup Wizard menu, or you can edit individual elements by accessing the various pages under the System menu such as 'Business', 'Billing' etc.

## Jobs
HMB is Job centric and creating your first Job is the the right place to start.

Note: it's important to read up on the section about backups.


## limitations
HMB can only run on a single device - for most people this will mean your phone.
The advantage is that HMB works even when you don't have a mobile connection, the disadvantage is that if you lose
or damage your phone you have just lost all your customer and job data and there is no way to share your HMB data with another team member.

So - you need to **backup** HMB on a regular basis - it's easy and only takes a moment - see the section below on backups.

# Jobs

A Job is used to track work we are doing for a customer.
![image](https://github.com/bsutton/handyman/assets/900408/4e920a47-d1dd-4c98-b2f6-b6311dad7302)


How you use a Job is fairly flexible but generally I recommend creating
a Job each time a customer books a service.  If you are working on a Job and the customer wants to add another task then just add a Task to the existing job.

A job is associated with a single customer and site (simply an address associated
with a customer) and Invoicing is done against a Job.

Within a Job you create Tasks, a Job must have at least one Task, but can
and usually has many Tasks.

A task is where we track time and materials used on the job and where we start when doing
job estimates.

As an example you might create a job called:

'Shed and Gates' 

Then within the Job you might have the following tasks
* order shed
* build shed
* order gate latch
* install gate latch

Once you have a Task you can add a checklist to track items that you need
to take or purchase to complete the task.

Items in you checklist that are marked as need to be purchased can be
seen in the global shopping list - so next time you go to the hardware store
you can access a single shopping list, mark items as purchased and track how much 
you paid for each item.

## Creating a Job
You create a Job by clicking the '+' icon on the Job list screen.

Enter a Job name and select a customer from the drop list. If it's a new customer then click the '+'
icon next to the Customer drop list to add a new customer. Whilst adding the customer you should add a contact and site.

Choose the billing type: (THIS IS NOT YET IMPLEMENTED)
* Time and Materials (T&M) - you will bill the customer for your time at an agreed hourly rate plus the cost of any materials.
* Fixed Price (Fixed) - you will be the customer an agreed amount.

Note: when creating a Task it will default to the same billing type as the Job but you can override this on a per Task basis allowing you to used a mixed billing model for the Job (e.g. some Tasks are Fixed , some are T&M).

## Billing Rates
The System screen allows you to enter a default Hourly Rate and a default Callout fee.
When creating a Customer you can set an alternate Hourly Rate or Call out fee which will then be used for Jobs and Tasks associated with that Customer.
When creating a Job you can enter a specific rate for that Job, otherwise it will default to the customer rate or if none, the system rate.

# Tasks
Tasks are where you will spend most of your time in HMB.
Task are used to estimate, track time, costs and materials.

Time is tracked by creating Time Entries and materials are tracked by adding them
to a Checklist associated with the Task.

![image](https://github.com/bsutton/handyman/assets/900408/e221738a-75ce-41dc-8439-91d598c41502)


# Time Entry
HMB can track the time you spend on a Job or more correctly, on a Task.

Time is tracked against a Task. Find the Job card, open it to see the list of Tasks.
You can start a task timer by click the '>' icon on the Task card.
When you stop working on a task you can click the '[]' icon to stop the timer.
The time is then added to the task.
You can also directly create and edit time entries from the Task screen - I use this more for correcting time entries rather than creating them.

![image](https://github.com/bsutton/handyman/assets/900408/beffccac-4b26-4f33-8e7b-a18e53bf34b1)


If you start a task when you already have one running HMB will prompt you to end the current task.
You can only track time against a single Task at a time.

If you have an active Task timer then it will appear on the top of the HMB main page. You can stop the task time directly from the main page.

# CheckLists
Each Task has an associated checklist.

Checklists allow you to track:
* tools that need to be packed
* tools that need to be purchased
* materials that need to be taken from stock - stuff that you have in your shed
* materials that need to be purchased.

Items added to your checklist that are marked as 'needing to be purchased' are added
to you global shopping list and will appear on the invoice (you can adjust these items at invoicing time).
![image](https://github.com/bsutton/handyman/assets/900408/27c312b3-d767-4c16-9f00-15573b5b51af)


# Shopping List
HMB has a global shopping list. This is a list of items that you need to purchase
to complete a Job.
You add Items to your shopping list by adding items in a Task's checklist and marking them as 'Materials - buy' or 'Tools - buy'.

You can add items to the shopping list by clicking the '+' icon on the Task card.

![image](https://github.com/bsutton/handyman/assets/900408/587f1608-560e-4077-b3a8-edcfd4c9dd1c)






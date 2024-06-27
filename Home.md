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
You can either progressively invoice for work down or wait until the task is complete.

Invoicing is very basic and you still need an external accounting package.

Currently HMB supports Xero and is able to upload an invoice directly into Xero.

# Getting started
You should start by going to the System menu and filling out the basic information requested.

If you are uncertain about any field just leave it blank for now.

HMB is Job centric and creating your first Job is the the right place to start.

Note: it's important to read up on the section about backups.

## limitations
HMB can only run on a single device - for most people this will mean your phone.
The advantage is that HMB works even when you don't have a mobile connection, the disadvantage is that if you loose
or damage your phone you have just lost all your customer and job data.

So - you need to backup HMB on a regular basis - it's easy and only take a moment - see the section below on backups.

# Jobs

A Job is used to track work we are doing for a customer.
How you use a job is fairly flexible but generally I recommend creating
a Job each time a customer books a service. 

A job is associated with a single customer and site (simply an address associated
with a customer) and Invoicing is done against a Job.

Within a Job you create tasks, a Job should have at least one task, but can
and usually has many tasks associated with it.

A task is where we track time and materials used on the job and where we start when doing
job estimates.

As an example you might create a job called:

'Shed and Gates' 

Then within the Job you might have the following tasks
* order shed
* build sheet
* order gate latch
* install gate latch

Once you have a task you can add a checklist to track items that you need
to take or purchase to complete the task.

Items in you checklist that are marked as need to be purchased can be
seen in the global shopping list - so next time you go to the hardware store
you can access a single shopping list, mark items as purchased and track how much 
you paid for each item.

# Time Entry
HMB can track the time you spend on a job.
Time is tracked against a task. Find the Job card, open it to see the list of tasks.
You can start a task timer by click the '>' icon on the Task card.
When you stop working on a task you can click the '[]' icon to stop the timer.
The time is then added to the task.

# Shopping List
HMB has a global shopping list. This is a list of items that you need to purchase
to complete a job.
You can add items to the shopping list by clicking the '+' icon on the Job card.
You can then add items to the shopping list by clicking the '+' icon on the
Shopping List card.

# Hardware Store
HMB has a hardware store. This is a list of items that you can purchase.
You can add items to the hardware store by clicking the '+' icon on the Job card.
You can then add items to the hardware store by clicking the '+' icon on the
Hardware Store card.

# Hardware Inventory
HMB has a hardware inventory. This is a list of items that you have purchased.
You can add items to the hardware inventory by clicking the '+' icon on the Job card.
You can then add items to the hardware inventory by clicking the '+' icon on the
Hardware Inventory card.


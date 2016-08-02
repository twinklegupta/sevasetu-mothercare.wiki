## DB Schema

![](https://github.com/twinklegupta/sevasetu-mothercare/blob/master/images/dbschema.png)

### mct_beneficiary

Stores data about mothers in rural areas, including details like name, husband's name, phone number, due date and ID of the field worker assigned.

### mct_field_workers

Maintains data about the field workers. One field worker may be assigned to many rural mothers/beneficiaries.

### mct_call_champions

Maintains details of call champions

### mct_user

Maintains details of the users of the web app who are mct_field_workers and mct_call_champions

###  mct_due_list

Stores details of action items that are due to be carried out including beneficiary ID, ID of the call champion who initiated the action item, intervention date (date the action needs to be carried out), ID of the action item (details of which are stored in table 'mct_checklist_master') and the reminder status.

### mct_callchampion_report

Stores details of conversations between the beneficiary and call champions, including call status,summary of conversation and action items to be carried out.

### mct_checklist_master

Stores details of action items including when (reference week number) and in what situation they need to be carried out.
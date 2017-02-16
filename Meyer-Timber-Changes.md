# Changes to Meyer Detailing App

Note: Test in **bold** means something needs to be added or modified.  If not in bold then it is background information on existing functionality.

## Builder Page

To get to the builder page you will need to login as a builder.

1. **Add to the builder page** "Orders Last 30 Days" (include customer name). This includes search function same as customer/admin and builder.   This is the same code as the other functions.   The 'Customer/Builder' column should only show the customer.  It should be the last table.

2. When the builder creates a job (clicks 'Add Job') they have the option of selecting a customer or not selecting one.

   a. If the builder does not select a customer (the initial select) once the job is completed  (by admin or detailer, clicks Detail on My Jobs then the ‘Complete’ button) they will get a **new email** requesting that they forward job to customer:

    Email to include:

          Please login to meyPLan and forward the following job to the customer:

                    Job No #
                    Ref
                    Address

    b.  If the builder has selected a customer(s) then the **new email** is slightly difference ‘The job has been the the customer ‘.   Same fields as above.

    *CONFIRM: what would be the text if the Job has a customer. How to get the Customer per Job

3. The builder needs to Amend a job (change anything as per ‘Amend’ link on Jobs Submitted) at any time.   This will implemented by adding and **additional ‘Amend’ link to the job line**.   This applies to the following list: **Jobs Forwarded, Jobs Completed, Orders last 30 days.**

4. For list Job Forwarded change link to ‘Review’ and remove ‘Select Customer’ function (including radio buttons) from the ‘Review Job’ form.   This function is now performed on the Customer Page implicitly.


## Customer Page

Note: Login as bjarvis@structalam.com.au

For the list ‘Jobs Submitted by Builder’ *change the ‘View’ form* that it has a new button at the bottom called ‘Order Job’.   The button will then *assign the job to the customer* (as per removed function Builder Page 4 - change Job.php) and bring up the form as if it ‘Review’ has been click in 'Orders Last 30 days' (also moves jobs to Jobs Completed).

## New Third Party Function

The purpose of this function is be able to add a third party to builder function e.g. Engineer.  The third pary can see the job in progress and only add documents to it.

1.  Need a new role 'Third Party' - needs new page/role like customer, builder admin etc.  **Add new admin function for this**.   The new admin function will clone the 'Customer' admin but will not contain any non text fields (i.e. Gold Class, Detail can complete etc are irrelevant).   

3.  The _builder (or admin)_ **when creating a new job or amending a job will be able to select the third parties associated with the job.**

4.  **The third party will have access to all their jobs presented in the same way as the builder (including not being able to see Quotes, i.e. same tables). **  When the third party click on a link next to the job (**change link to 'review'**) they will be able to **upload Plans** (everything on the form will be read only,  they will not be able to delete documents)
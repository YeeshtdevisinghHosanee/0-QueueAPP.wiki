Covid-19 is an uncommon issue that is affecting the whole world today. Everybody is trying in their own way to protect themselves, their friends and family. Medical officers are also doing their best to save human lives. Many other officers are working to ensure that we are not deprived from electricity, water, transport and food. To me, these people, are my great soldiers and I am immensely grateful to them for their commitments in this crisis.
I believe that we, software engineers, can also stand up, to work on objectives similar to these great soldiers, to reduce the stress arising because of Covid-19. 

I believe that if we want a no-contact environment, we should have an electronic ticketing system to serve the customers, which I have named as, 0-QueueAPP, in my project. I also believe that many big enterprises/businesses may have the required IT resources to set up a ticketing system. But what about those small business enterprises, in the case of a sole trader who does not have IT background skills to set up an e-ticketing system. In addition to the IT skills needed, but who also is not financially ready to pay for this kind of service. In the end, we see crowded and long queues at supermarkets, dental clinics, hospitals, banks and many other public places.

Here comes the deal, what if these sole traders/businesses do not have to pay anything and no technical IT skills? Yes, yes! I believe this is possible. After having researched on the different possibilities, today, I believe that IBM Cloud application and services can assist these sole traders to reduce the number of queues in their outlets. 

IBM Cloud has a free plan for both Cloud Foundry PHP app and Cloudant, which will be beneficial to many sole traders. With my documentation, the sole traders will be able to sign up to an IBM Cloud account to get access to the portal. After signing in to the portal, with a single click, he/she can install Cloud Foundry PHP app and Cloudant on IBM Cloud, download my PHP codes from github, configure the required Cloudant database configurations . He/she will have to host the PHP codes on a web server or IBM Cloud. Last, but not least,   test and use the e-ticketing system.

In the ticketing system, an enterprise may have one or many branches/outlets, with many counters per outlet. An agent will have to input details of branches, counters and the serving time details such as date to serve, starting time and ending time of counter, the time duration to serve the customer (i.e DD-MM-YYYY, 9am, 4pm, 15 minutes per customer).No Booking will be allowed outside the starting and ending date and time. The system also detects when counters are full and displayed a message to the customer.

Prior to a booking, a customer will have to sign up to get his/credentials. Signing in to the system, allows the system to identify the customer so that the customer cannot make multiple booking per day. The system displays the different counters with their respective branch information to the customer. The latter can then select the counter of his/choice and collect a ticket.  The customer will have to use a tablet/mobile phone to present the ticket to the counter. The wordings in the ticket is sufficiently big so that the counter can read the characters from at least a distance of 1 meter.

The e-ticketing system is best suited for sole traders who do not have the financial means, especially in African countries or poor regions. Bigger enterprises can also use the system, with recommendation to add more security features such as IBM Cloud App ID for single sign on or any other security features.


**The following 17 steps will help you to install, test and use the 0-QueueAPP E-Ticketing system**:

1. Firstly, you are requested to sign up for an IBM Cloud account.
2. Then sign in to your Cloud portal.
1. Create a PHP app with IBM Cloud Foundry.
4. Test the default PHP page, provided by IBM Cloud.
5. Create a cloudant service. IBM cloudant is a noSQL database. The PHP codes for the e-ticketing system, will call the 
   database for retrieveing, inserting, deleting or updating information.
6. Create a Cloudant connection for the PHP app created.
7. Test database cloudant.
8. Create 7 Cloudant databases for your 0-QueueAPP codes.
   The seven databases are: tbl_counter, tbl_superuser, tbl_login, tbl_branch, tbl_counter_criteria, tbl_client, 
   tbl_clientlog
9. Download the 0-QueueAPP e-ticketing system codes from github on the following link: 
   https://github.com/YeeshtdevisinghHosanee/0-QueueAPP.git
10. Update qa_connection.php file with the correct, username, password , URL and time zone. The timeout seconds, you can 
    leave it to 300s, unless you want to modify it.
11. Host the 0-QueueAPP codes on any web hosting you want.
13. Test the 0-QueueAPP first page. 
    The PHP codes of the 0-QueueAPP e-ticketing system is fully operational and can be hosted on any PHP web hosting 
    providers. IBM Cloud can also be a good option to host the codes (website).
13. Login as an agent, also known as an administrator or admin. Input the following credentials: username-> admin, 
    password -> admin
    The system, will automatically allowed the first agent to log into the agent portal. By then, the first agent can 
    reset his/her password.
15. The agent will have to configure branches, also known as outlets. The name of each branches needs to be configured in 
    the system. The identification number of each branch will be automatically generated by the system.
16. The agent will have to configure the details of each counter. For example, we can have 10 counters for outlet A, 5 
    counters for outlet B. Therefore, 15 entries will
    have   to be recorded by the agent.
17. When required, information on the starting time, ending time and serving time (in minutes), will have to be recorded. 
    For example, counter 1 will serve at outlet A on day DD-MM-YYYY, starting time from 8am to 16 pm, for a duration of 30 
    minutes per customer. These information will need to be input in the system by the agent. Any agents have also the 
    possibility to monitor tickets for their respective branch/outlet. They can change status of tickets from “progressed” 
    to “done”, after serving the customer.
18. Test the Customer portal
      *  sign up an account as customer
      * sign in as a customer
     * Grid view displays the available counters in the current day in  the form of rows and columns.	
     *  Prior to booking, the e-ticket system validates on the following scenarios before dispatching a ticket to the 
        customer.
        1.  It checks if there is any available counters on the current day.
        1. It checks if the customer has already done a previous booking on the current day. If the customer has 
           already done a booking, the system will not allow for further booking on the current day.
         1.  If the current date and time is ahead of ending time of the counter, no booking is allowed on the system 
          (message to customer-> counter already closed).
          1. If the current date and time is early to the date and time of the starting time of the counter, no booking is 
             allowed on the system(message to customer-> counter not yet opened).
          1. If counter is booked, no further booking allowed. (message to customer-> counter is booked).

     *  Collection of ticket after prior booking. The customer is expected to save the e-ticket on his/her mobile. The e- 
        ticket is an html file which can be saved on any mobile devices. It displays details such as the date and time to 
        be served, identification number(ID) of the ticket, counter number of the branch, the username of the customer and 
        the branch name.

**Additional resources on**: https://github.com/YeeshtdevisinghHosanee/0-QueueAPP
1. More documentation in zipped file "Documentation.zip" on github
1. The codes for the website is also uploaded on github under filename "0-QueueAPP_v1.zip".

**More video guides on the following links:**

 



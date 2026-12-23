<!--

persistent: true 

icon: img/rc_logo.png

version: 0.0.1

tocDepth: 1

//Bootstrap 
link:     https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css 
script:   https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js 

@onload
window.sendData = async function sendData(payload) {
    console.log("Sending Data");

    let url='https://default3ded8b1b070d462982e4c0b019f460.57.environment.api.powerplatform.com:443/powerautomate/automations/direct/cu/31/workflows/9499ed4abd1444a48784c1c51add2e97/triggers/manual/paths/invoke?api-version=1&sp=%2Ftriggers%2Fmanual%2Frun&sv=1.0&sig=bFCTV0SCLuJDFDba8BkG9VaLR9VAo6187MAoa8dm13I';
    try {
        const response = await fetch(url, {
            method: 'POST',
            
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify(payload),
        });
        console.log("Request sent successfully to Power Automate");
        send.lia("true")
        return "Submission Successful"; 
    } catch (error) {
        console.error("Error:", error);
        alert(error)
        send.lia("Update Failed", [], false)
        return "Error sending data";
    }
}

//This function checks the users current progress through the knowledge checks
// and any other required materials before revealing the "Submit Scores" button
// at the end of the tutorial
window.evalSubmit = function evalSubmit(){
    
    let showSubmit=true;
    let checklist="";

    /* 
    * Note - This script doesn't verify the RC Username. The user may not have one when completing this
    *        tutorial. But this check could be added to enforce the creation of an RC account. 
    */

    //Verify Full Name has been set
    if(fullname.startsWith("anon_")){
        checklist+="<li>Enter your Full Name</li>";
        showSubmit=false;
    }

    //Verify user email has been set
    if(user_email.startsWith("anon_")){
        checklist+="<li>Enter an Institutional Email</li>";
        showSubmit=false;
    }

    let total_score=0;
    for (const key in user_scores) {
        total_score+=user_scores[key].score;
    }

    //Verify all questions have been correctly answered
    if(total_score !== Object.keys(user_scores).length){
        checklist+="<li>Finish all Knowledge Checks</li>";
        showSubmit=false;
    }

    if(showSubmit){
        document.getElementById("submit_scores").hidden = false;
        document.getElementById("warn_to_complete").hidden = true;
    }
    else{
        document.getElementById("submit_scores").hidden = true;
        document.getElementById("warn_to_complete").hidden = false;
    }
        
    document.getElementById("check_list_to_submit").innerHTML = checklist;
    
}

//User Information
window.user_name="anon_user";
window.user_email="anon_email";
window.fullname="anon_no_name";

//User Knowledge Check Scores TODO
window.user_scores={
  ROLES_OWNERSHIP:{score:0, question:"Knowledge Check 1.1", slide:"✏-Knowledge-Check-1"},
  TIER_SELECTION:{score:0, question:"Knowledge Check 2.1", slide:"✏-Knowledge-Check-2"},
  BACKUP_RESPONSIBILITY:{score:0, question:"Knowledge Check 2.2", slide:"✏-Knowledge-Check-2"},
  PL_ADD_COLLABORATORS:{score:0, question:"Knowledge Check 3.1", slide:"✏-Knowledge-Check-3"}
};

//User Feedback
window.user_rating='';
window.user_comments='';

@end



-->

# Research Computing PetaLibrary Training

<script hidden>
  sendData({type:"visit", course_title:"PetaLibrary Training", course_url: window.location.href});
  "LIA: wait"
</script>

Unlock the potential of your data with this introductory training on Research Computing's PetaLibrary service, designed to help you efficiently store, share, and archive research data. You will learn:

 * about the different storage tiers
 * how to manage data access and file permissions
 * and how to integrate PetaLibrary into your active research workflows! 

<div style="width:50%; margin: 15px auto;">

![Two researchers collaborate in a detailed cartoon data center featuring a central "PETALIBRARY" server. The high-capacity storage hub is smiling, with its side panel clearly showing "PETABYTES 100+ PB" amid other scientific data icons.](img/PetaLibrary_Banner.png)<!-- style="border:solid black 1px; border-radius: 15px;" -->

</div>


> [!IMPORTANT] 
> We aim to make our online resources accessible to everyone. If you encounter any barriers in the materials contained in this tutorial, please report them through our [support request form](https://colorado.service-now.com/req_portal?id=ucb_sc_rc_form).

---

## Overview

The PetaLibrary is a University of Colorado Boulder Research Computing service that supports the storage, archival, and sharing of research data. It is available to any researcher affiliated with the University of Colorado System (Boulder, Anschutz, Denver, Colorado Springs) at an internal cost rate. It is available at an external cost rate to researchers from other RMACC institutions. 

**Key Points for PetaLibrary Storage:**  

 * Data storage is purchased in TeraByte (TB) units at an annual rate. For reference, 1 TeraByte (TB) = 1,000 GigaBytes (GB).
 * All data stored in PetaLibrary must adhere to the [PetaLibrary Terms of Service](https://www.colorado.edu/rc/resources/petalibrary/tos). 
 * A PetaLibrary allocation on its own is a single copy of your data that is not backed up. Details and options for backing up your research data are described in the [PetaLibrary Allocation Tier Documentation](https://curc.readthedocs.io/en/latest/petalibrary/allocation_types.html).


<div style="display: flex; align-items:center; padding:1em; border-top: dashed 1px; border-bottom: dashed 1px; " >

  <img alt="Read the Docs Logo" src="img/RTD_Logo_Dark.svg" style="width:150px; margin-right:15px; background-color:white; border-radius:5px; padding:5px;"> 

  <p style="margin-bottom:0;" > This tutorial provides a quick overview of CURC's PetaLibrary service. For more detailed information, please see [PetaLibrary's online documentation](https://curc.readthedocs.io/en/latest/petalibrary/index.html) </p>

</div>

---

## Setting Up an Allocation 


<lia-keep>  

<div class="alert alert-primary" role="alert">
  This is a Bootstrap 5 alert box!
</div>

<button type="button" class="btn btn-success">Bootstrap Button</button>

    <div class="card-deck">
        <div class="card border-dark">
            <div class="card-body">
                <h5 class="card-title">Card title</h5>
                <p class="card-text">This is a longer card with supporting text below as a natural lead-in to additional content. This content is a little bit longer.</p>
            </div>
        </div>
        <div class="card border-dark">
            <div class="card-body">
                <h5 class="card-title">Card title</h5>
                <p class="card-text">This is a longer card with supporting text below as a natural lead-in to additional content. This content is a little bit longer.</p>
            </div>
        </div>
        <div class="card border-dark">
            <div class="card-body">
                <h5 class="card-title">Card title</h5>
                <p class="card-text">This is a longer card with supporting text below as a natural lead-in to additional content. This content is a little bit longer.</p>
            </div>
        </div>
    </div>
</lia-keep>

<!---
flowchart TD

    A@{shape: text, label: "The first step in creating an allocation is determining which of the four PetaLibrary tiers provides the right performance and backup level for your research. Each type will be explained in greater detail in the next section 'Allocation Tiers'." }

    B@{shape: text, label: "Once you have determined the appropriate tier, your next step will be to submit an allocation request using the <a href='https://powerforms.docusign.net/189e8917-6143-431e-ad8a-663bddf6a345?env=na2&acct=088d5d64-ef4d-40bb-acf2-480eabbf546d&accountId=088d5d64-ef4d-40bb-acf2-480eabbf546d'>Docusign Form</a>. Be aware that allocation's are purchased in TB units, with a minimum size of 1TB and a maximum size of 200TB." }

    C@{shape: text, label: "After the request has been processed and your allocation has been provisioned, you will want to start using your allocation. The 'Access an Allocation' section of this tutorial covers how access is granted to an allocation's data storage and tools for transferring data to and from the allocation. " }

    style A_Plot fill:#d4e6f1,stroke:#2874a6,stroke-width:2px,color:#154360
    style A text-align:left
    style B_Plot fill:#d5f5e3,stroke:#239b56,stroke-width:2px,color:#145a32
    style B text-align:left
    style C_Plot fill:#fcf3cf,stroke:#d4ac0d,stroke-width:2px,color:#7d6608
    style C text-align:left


   subgraph A_Plot["Step 1: Choose a Tier"]
      direction LR
      A
    end

    subgraph B_Plot["Step 2: Submit a Request"]
      direction LR
      B
    end

    subgraph C_Plot["Step 3: Access the Allocation"]
      direction LR
      C
    end

    A_Plot -> B_Plot
    B_Plot -> C_Plot
    
--->


---

### PetaLibrary Roles

Before getting into the details of the different PetaLibrary tiers or various data transfer tools, it is important to understand the different roles that govern access to the allocation. Those roles are the owner, the technical contact, and the billing contact. 

<!-- TODO - Consider converting into a table -->

---

<section>
#### Owner - Required 
* Holds full authority over all allocation changes, including file permissions, storage size, and data deletion.
* Takes sole responsibility for PetaLibrary expenses and payments.
* Serves as the only role authorized to designate a new owner or close an allocation.
* Can appoint Technical and Billing contacts to act as delegates for normal operations.
* **Recommended Assignee**: PI, Faculty Advisor, or Researcher
</section>

---

<section>
#### Technical Contact - Optional
* Authorized to make almost any operational change that the owner can make, except for closing an allocation or designating a new owner.
* Excluded from billing-related communications.
* **Recommended Assignee**: Lab Manager, Lead Graduate Student
</section>

---

<section>
#### Billing Contact - Optional
* Shares the exact same operational permissions as the Technical Contact.
* Receives all billing-related messaging, such as annual invoices and renewal notices.
* **Recommended Assignee**: Department Accountant or SpeedType Manager 
</section>

---

> [!IMPORTANT]
> We strongly advise against listing students as allocation Owners, as their graduation complicates future allocation management.


---

### ✏ Knowledge Check 1

<div style="width:45%; margin: 15px 2.5%; float:left; ">

![Two researchers collaborate in a detailed cartoon data center featuring a central "PETALIBRARY" server. The high-capacity storage hub is smiling, with its side panel clearly showing "PETABYTES 100+ PB" amid other scientific data icons.](img/PetaLibrary_Banner.png)<!-- style="border:solid black 1px; border-radius: 15px;" -->

</div>


<div style="width:40%; border: solid black 1px; padding:10px; border-radius: 15px; float:left; margin: 15px 2.5%;" >

Who is the recommended owner of a PetaLibrary Allocation?

[( )] Lead Graduate Student
[(X)] Primary Investigator (PI)
[( )] Department's SpeedType Manager
[( )] No one, the "owner" is an optional role
<script>
let response = ""

if("@input" === "0" ){
  response = "<b>Not Quite.</b> <br> We recommend assigning Graduate Students and Lab Managers as Technical Contacts, which authorizes them to perform routine operations like modifying permissions or requesting quota increases but leaves final authority of the allocation with its owner. <br> <br>"
} else if ("@input" === "1") {
  response = "<b>Correct!</b> <br> Because only the allocation's owner may close an allocation or transfer ownership, we highly recommend assigning this role to the PI or another full time researcher. <br> <br>"
} else if("@input" === "2"){
  response = "<b>Not Quite.</b> <br> We recommend listing SpeedType managers as a Billing Contact, which ensures they are included in billing communications and authorizes them to handle common billing tasks (e.g. updating the allocation's SpeedType).  <br> <br>"
} else if("@input" === "3"){
  response = "<b>Not Quite.</b> <br> All allocations must have a designated owner. Only the Billing Contact and Technical Contact roles are optional. <br> <br>"
}

document.getElementById("roles_question_responses").innerHTML = response

if ("@input" === "1") {
  user_scores["ROLES_OWNERSHIP"].score=1;
  send.lia("true")
} else {
  send.lia("")
}

"LIA: wait"
</script>

<div id="roles_question_responses"></div>

</div>
<div style="clear:both"></div>


---

## Choosing an Allocation Tier 

| Allocation Tier  | Compute Node Access? | Common Use Case |
| :---  | :---: | :--- |
| **Active^1^** | ✅ (YES)| Data actively being computed on via Alpine or Blanca. |
| **Archive^2^** | ❌ (NO)| Long-term cold storage for completed projects or raw datasets. |
| **Active + Archive^3^** | ✅ (YES)| Working data that requires an automatic copy for safety. |
| **Archive + DR^4^** | ❌ (NO)| Irreplaceable cold data requiring off-site disaster recovery backups. |

        {{1}}
*************
Active Tier 

The most performant PetaLibrary tier, designed for direct access from all compute environments (Alpine, Blanca, and Open OnDemand). *Note: The parallel scratch filesystem is still faster for active job I/O.* 
*************

        {{2}}
*************
Archive Tier

PetaLibrary archive allocations are configured to maximize data integrity over performance. As such, archive allocations are not accessible from compute nodes, but can be accessed via common [data transfer tools](#Data-Transfer-Tools).
*************

        {{3}}
*************
Active + Archive Tier

Provides direct access to the Active tier while the system automatically replicates a copy of your data to the Archive tier in the background.
*************

        {{4}}
*************
Archive + DR
Provides all the benefits of the Archive tier plus an added layer of protection with monthly backups of your data to an offsite location. Data backup and restoration is fully managed by CURC.

*************

      {{5}}
*************
<div style="display: flex; align-items:center; padding:1em; border-top: dashed 1px; border-bottom: dashed 1px; " >

  <img alt="Read the Docs Logo" src="img/RTD_Logo_Dark.svg" style="width:150px; margin-right:15px; background-color:white; border-radius:5px; padding:5px;"> 

  <p style="margin-bottom:0;" > You can find an in-depth comparision of the different tiers, and current pricing, in the [PetaLibrary Allocation Tiers Documentation](https://curc.readthedocs.io/en/latest/petalibrary/index.html) </p>

</div>

*************

---

### Data Recovery

**Please be aware that:**
* It is the sole responsiblity of the allocation owner to ensure critical data are backed up ([PetaLibrary Terms of Service](https://www.colorado.edu/rc/resources/petalibrary/tos)). 
* The PetaLibrary Active and Archive tiers only provide a single copy of your files and *do not include backups* of your data.
* The PetaLibrary Active+Archive tier provides *local backups* of your data.
* The Archive+DR (DR=disaster recovery) tiers provides *offsite backups* of your data.


> [!TIP]
> If you have any questions or concerns about data recovery related to PetaLibrary, please reach out to CURC's User Support team through the [online support request form](https://colorado.service-now.com/req_portal?id=ucb_sc_rc_form).


---

### ✏ Knowledge Check 2

{{0}}
<div style="width:80%; border: solid black 1px; padding:10px; border-radius: 15px; margin: 15px 10%;" >

<!-- 
data-solution-button="off" 
data-text-failed="Not Quite." 
data-text-solved="Correct! "-->
Which PetaLibrary tier is required if you need to access your data storage from an Alpine or Blanca compute node?

[(X)] Active (or Active + Archive)
[( )] Archive
[( )] Archive + DR
[( )] All tiers allow compute node access
<script>
let response = ""
if ("@input" === "0") {
  response = "<b>Correct!</b> <br> Active allocations are configured for direct compute access. Archive allocations maximize data integrity over performance and can only be accessed interactively on login nodes. <br> <br>"
} else if("@input" === "1" || "@input" === "2" || "@input" === "3"){
  response = "<b>Not Quite.</b> <br> Remember that archive-based tiers prioritize data integrity over performance and cannot be mounted directly to compute nodes. <br> <br>"
}

document.getElementById("tier_question_responses").innerHTML = response

if ("@input" === "0") {
  user_scores["TIER_SELECTION"].score=1;
  send.lia("true")
} else {
  send.lia("")
}

"LIA: wait"
</script>

<div id="tier_question_responses"></div>

</div>

--- 

{{1}}
<div style="width:80%; border: solid black 1px; padding:10px; border-radius: 15px; margin: 15px 10%;" >
Who is responsible for ensuring data stored in a PetaLibrary Allocation is backed-up?  

<!-- 
data-solution-button="off" 
data-text-failed="Not Quite." 
data-text-solved="Correct! "--> 
[(X)] The allocation's owner
[( )] Research Computing
[( )] No one, data backups are automatically handled by the system. 
<script>
//Expected format for @input is an index - 0 (first entry), 1 (second entry), so on..
let response = ""

//  Owner - Correct Answer
if ("@input" === "0") {
  response = "<b>Allocation Owner - Correct!</b> <br> As noted in the <a href=\"https://www.colorado.edu/rc/resources/petalibrary/tos\">PetaLibrary Terms of Service</a>, \"The PetaLibrary allocation owner is solely responsible for ensuring critical data are backed up.\" <br> <br>"
} 

//RC 
if ("@input" === "1") {
  response = "<b> Research Computing... - Not Quite.</b> <br> While RC staff are happy to answer questions and provide guidance on data backups, they are not responsible for data backups. <br> <br> As noted in the <a href=\"https://www.colorado.edu/rc/resources/petalibrary/tos\">PetaLibrary Terms of Service</a>, \"Neither Research Computing nor the University assume any responsibility for assuring the fitness of any “backup” or replication of data, including but not limited to “backup” or replication services provided as part of the PetaLibrary itself.\" <br> <br>"
} 

// No One
if ("@input" === "2") {
  response = "<b> No one... - Not Quite.</b> <br> Not all PetaLibrary tiers include data backups and even those that do are provided as a service, not a guarantee. <br> <br> As noted in the <a href=\"https://www.colorado.edu/rc/resources/petalibrary/tos\">PetaLibrary Terms of Service</a>, \"Neither Research Computing nor the University assume any responsibility for assuring the fitness of any “backup” or replication of data, including but not limited to “backup” or replication services provided as part of the PetaLibrary itself.\" <br> <br>"
} 

document.getElementById("data_backup_question_responses").innerHTML = response

if("@input" === "0"){
  user_scores["BACKUP_RESPONSIBILITY"].score=1;
  send.lia("true")
} else { send.lia("")}

//Note - the wait line is required for lia to properly use the send option to the quiz

"LIA: wait"
</script>

<div id="data_backup_question_responses"></div>

</div>




---

## Accessing an Allocation

Access to a PetaLibrary allocation is securely managed using a **Linux Access Group**. 

When an allocation is created, it is assigned to either an existing RC group or a newly created one. To grant a new researcher access to the files:

<!--- TODO: Convert to a diagram/flowchart --->

1. The user must first create a Research Computing account.
2. The PetaLibrary **Owner** or **Technical Contact** must submit a support ticket requesting the user be added to the Linux group.
3. In the request, specify the name of the PetaLibrary allocation. This is especially important for users who are listed as an Owner or Technical Contact on multiple allocations. 

<!--- TODO: Provide additional information on management of File Permissions --->
> [!NOTE]
> Individual file permissions within the allocation are still controlled by standard Linux commands (e.g. `chmod`). It is up to the allocation's users to manage file permissions, but the User Support Team can provide guidance and assistance via the [Support Request Form](https://colorado.service-now.com/req_portal?id=ucb_sc_rc_form). 


### Data Transfer Tools
Depending on your workflow, there are several ways to move data in and out of your allocation:

* **Globus:** The recommended method for large data transfers. You can also create a *Globus Guest Collection* to securely share PetaLibrary data with external collaborators who do not have CURC accounts.
* **Local Mounting (SMB/CIFS):** You can mount your PetaLibrary allocation directly to your local Mac, Windows, or Linux workstation while connected to the campus VPN. 
* **Rclone / SFTP:** Ideal for backing up local data directly to your allocation via the command line.

<div style="display: flex; align-items:center; padding:1em; border-top: dashed 1px; border-bottom: dashed 1px; " >

  <img alt="Read the Docs Logo" src="img/RTD_Logo_Dark.svg" style="width:150px; margin-right:15px; background-color:white; border-radius:5px; padding:5px;"> 

  <p style="margin-bottom:0;" > You can find additional information on these and other data transfer tools in the [PetaLibrary Data Transfers Documentation](https://curc.readthedocs.io/en/latest/petalibrary/data_transfer.html) </p>

</div>

--- 

### ✏ Knowledge Check 3


<div style="width:80%; border: solid black 1px; padding:10px; border-radius: 15px; margin: 15px 10%;" >

Which PetaLibrary Role has authorization to approve access to an allocation's files and directories? (Select all that apply)  

<!-- 
data-solution-button="off" 
data-text-failed="Not Quite. Make sure to select ALL of the suitable PetaLibrary Roles." 
data-text-solved="Correct!"-->
[[X]] Technical Contact
[[X]] Owner
[[X]] Billing Contact 
[[ ]] Primary Investigator or Research Advisor
<script>
//Expected format for @input is a numeric array
// [0,0,0,1] 
let response = ""
let check = 0

//  Neutral Net
if (@input[0] == "1") {
  response += "<b>Technical Contact - Correct!</b> <br> Technical contacts are authorized to request most changes on behalf of the PetaLibrary owner. <br> <br>"
  check+=1
} 

//Spreadsheet 
if (@input[1]  == "1") {
  response += "<b> Owner - Correct! </b>  <br> The Owner is authorized to request changes to an allocation. They are also the only one authorized to retire an allocation or selecting a new owner. <br> <br>"
  check+=1
} 

// CFD Simulation
if (@input[2] == "1") {
  response += "<b> Billing Contact - Correct!</b> <br> Billing contacts are authorized to request most changes on behalf of the PetaLibrary owner. <br> <br>"
  check+=1
} 

// Hosting a website
if (@input[3] == "1") {
  response += "<b> PI or Advisor - Not Quite.</b> <br> A PI or advisor for a student researcher are not necessarily authorized to make PetaLibrary changes. They may only requests changes if they are one of the approved PetaLibrary Roles (Technical Contact, Billing Contact, or Owner). This is why we recommend listing the PI or advisor as the owner of an allocation. <br> <br>"
  check-=1
} 

document.getElementById("pl_add_collaborators_question_responses").innerHTML = response

if(check == 3){
    user_scores["PL_ADD_COLLABORATORS"].score=1;
  send.lia("true")
} else { send.lia("")}

//Note - the wait line is required for lia to properly use the send option to the quiz
"LIA: wait"
</script>

<div id="pl_add_collaborators_question_responses"></div>

</div>



## Knowledge Check Results


<section style="display: flex; flex-wrap: wrap; gap: 20px; align-items: stretch;">

<div style="flex: 1; min-width: 280px; border: 1px solid black; border-radius: 15px; padding: 10px;">

<p style="text-align: center; font-size: 1.25em; font-weight: bold;">Knowledge Check Scores</p>

<script style="padding: 11px; background-color: transparent;">
let score_msg = '<!-- data-sortable="false" -->| Question | Score |\n|--:|:--|\n';
let total_score = 0;
for (const key in user_scores) {
  total_score += user_scores[key].score;
  score_msg += "|[" + user_scores[key].question + "](#" + user_scores[key].slide + ")|" + user_scores[key].score + "|\n";
}
score_msg += "|**Final Score**|" + total_score + "/" + Object.keys(user_scores).length + "|\n";

evalSubmit();
"LIASCRIPT: " + score_msg;
</script>

</div>

<div style="flex: 1; min-width: 280px; border: 1px solid black; border-radius: 15px; padding: 10px;">

<p style="text-align: center; font-size: 1.25em; font-weight: bold;">User Information</p>

<!--- WARNING/NOTE - The compressed format of the table below is needed to ensure LiaScript properly parses the mix of html and LiaScript formatted markdown. If this is expanded for readability, it will break the interpreter --->

<!-- data-sortable="false" -->
| Attribute | Value |
| ---: | :--- |
| Full Name | <script input="text" placeholder="Jane Doe">let fullname_temp = "@input"; if (fullname_temp) { fullname = fullname_temp; evalSubmit(); fullname_temp; } else { evalSubmit(); "Enter Full Name"; }</script> |
| RC Username | <script input="text" placeholder="ralp1234">let user_name_temp = "@input"; if (user_name_temp) { user_name = user_name_temp; evalSubmit(); user_name_temp; } else { evalSubmit(); "Enter Username"; }</script> |
| Email | <script input="email" placeholder="e.g. ralphie@colorado.edu">let user_email_temp = "@input"; if (user_email_temp) { if (user_email_temp.endsWith(".edu") || user_email_temp.endsWith(".gov")) { user_email = user_email_temp; document.getElementById("score_email_warning").innerHTML = ""; } else { document.getElementById("score_email_warning").innerHTML = "WARNING - Please enter an institutional email (.edu) or government email (.gov)"; } evalSubmit(); user_email_temp; } else { evalSubmit(); "Enter Email"; }</script> |

<p id="score_email_warning" style="color: red;"></p>

</div>

</section>

---

<div style="width:50%; border: solid black 1px; padding:10px; border-radius: 15px; margin: auto;" >

<p style="text-align: center; font-size: 1.25em; font-weight: bold;">Submit Scores</p>

<div id='warn_to_complete' style='padding-left:30px;font-weight:bold;'>
  <p> To submit your scores, you must first: </p>
   <ul style='padding-left:30px' id="check_list_to_submit">
  </ul>
</div>

<div id='submit_scores' >

<script input="submit" default="Submit Scores" style="display:block; text-align:center;"  >

    let total_score=0;
    for (const key in user_scores) {
        total_score+=user_scores[key].score;
    }

    sendData({type:"scores",
                username: user_name, 
                fullname: fullname, 
                email: user_email, 
                course_title:"PetaLibrary Training", 
                course_url: window.location.href, 
                score: ''+ total_score + "/" + Object.keys(user_scores).length})
    "Scores Sent"
</script>
</div>

</div>

---

## Conclusion

**Congratulations! You have completed CURC's PetaLibrary Quick Start Guide!**

If you have specific questions about CURC resources, please fill out our [support request form](https://colorado.service-now.com/req_portal?id=ucb_sc_rc_form).

To learn more about Research Computing, consider:

* Reading the [Online Documentation](https://curc.readthedocs.io/en/latest/getting_started/navigating_docs.html).
* Attending a [Workshop Training Session or Consult Hours](https://curc.readthedocs.io/en/latest/getting_started/trainings_and_consults/index.html).

--- 

<div style="width:40%; border: solid black 1px; padding:10px; border-radius: 15px; margin: 0 auto;" >

Please let us know how useful you found this online training: 
<br> 
<script input="select" aria-label="choose an option" value="" options="Very useful | Somewhat useful | Neutral | Not so useful | Not very useful">
    let user_rating_temp = "@input"; 
    if (user_rating_temp) { 
        user_rating = user_rating_temp;  
        user_rating_temp; }
    else { 
         "Select a rating"; }
</script>

<br>

Please provide any comments you would like to share with us on this course: 

[[___ ___ ___ ___]]
<script>
  let user_comments_temp=`@input`
  if(user_comments_temp){
    user_comments=user_comments_temp;
  }

  if(user_comments !== "" || user_rating !== ""){
        sendData({type:"feedback",
                user_comments: user_comments, 
                user_rating: user_rating, 
                course_title:"PetaLibrary Quickstart Guide", 
                course_url: window.location.href});
        document.getElementById("feedback_status").innerHTML = "Submitted";
        "Submit Feedback"
    }
</script>

<p> Feedback Status: <span id="feedback_status" style="font-weight:bold">Pending Submission...</span></p>

</div>


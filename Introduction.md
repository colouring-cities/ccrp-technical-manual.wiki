


Below are additional diagrams produce by Ed Chalstrey in 2022 showing the development flow for open code development and platform testing at the Phase 1 (2016-2022) to Phase 2 (2023 onwards): 

![Ed current development flow](https://user-images.githubusercontent.com/42236514/184835367-d65695c7-bf55-42bb-9d7f-e9ebe55d3af8.JPG)

![ed long term development flow](https://user-images.githubusercontent.com/42236514/184835398-5d81923a-abfb-49b1-81fd-23deb70b116a.JPG)
_Image produced by Ed Chalstrey 2022_

***

##  Overview of Colouring Cities platform set-up

## **Key steps**

* Commitment by CCRP participating academic institution to CCRP aims and protocols; CCRP partner legal team assessment to check wording and identify inclusion of additional legal disclaimers etc. as required; securing of set-up grant;
* Inclusion of CCRP partner on the Alan Turing CCRP website page, and on open manual pages-including a dedicated country page;
* Provision of access to free Colouring Cities domain name from the Alan Turing Institute;
* Provision of acccess to co-work on Colouring Cities core colouring GitHub repository and documentation and set up environment;
* One-one-sessions available from the Alan Turing Institute, as well as access to group CCRP technical meetings
* Coordinate server access and credits;
* Secure access to open building footprint data;
* Work with PI Tailor to tailor subcategories to suit geographic location- translation and content
PI to suit edit to edit text & CCRP partner institution 
* Maintain, manage and develop platforms
* Work on core colouring code with CCRP partners and release country specific code
* Co-work on papers and support research initiatives


## Information for engineers transitioning from Colouring London to the new Colouring Cities colouring-core Configuration

Our aim is to maximise collaboration amongst the codebases represented in https://github.com/colouring-cities, as well as maximising sharing of standardised datasets. The CCRP strategy for 2023 involves  a transition from CCRP partners forking and adapting Colouring London prototype to suit national/regional requirements, to a model allowing CCRP PI and engineering teams to co-work on Colouring Cities core code to increase efficiency, lower engineering costs for countries, and maximise skills and knowledge sharing

_Updated below by Mike Simpson, CCRP Research Software Engineer for the Alan Turing Institute/Newcastle University (Feb 2023)_

As we move from the Colouring London prototype to the expanding Colouring Cities Research Programme (CCRP), we have decided to make several changes to the [colouring-cities organisation](https://github.com/colouring-cities/) on GitHub to enable better collaboration between the various projects.

We do not expect these changes to significantly impact the existing “Colouring...” projects. However, we have detailed the changes in this document to minimise confusion and explain our vision for the CCRP moving forward.
Colouring Core, The idea behind creating the ‘colouring core’ platform is to have a single base repository from which all other Colouring Cities projects are forked. That way, developers on all projects can share their features and innovations with the rest of the CCRP by folding those changes back into the Core platform.

**Colouring London transition**

The problem was that several projects were already forked from the Colouring London repository. For example, the two projects shown in the diagram below.

<img width="344" alt="Screenshot 2023-02-15 at 13 50 16" src="https://user-images.githubusercontent.com/42236514/219045807-2576ddee-ab99-4ae0-87f2-e646e5a4b0a2.png">

Introducing a new ‘core’ repository into this organisation structure would have led to additional work for the Colouring London team, and all the projects forked from Colouring London.
Instead, we decided to go with a new structure, which involved renaming some of the Colouring Cities Repositories:
•	We renamed the ‘colouring-london’ repository to ‘colouring-core’.
•	A new ‘colouring-london’ repository has been created, forked from ‘colouring-core’.
We appreciate that this may cause some confusion, but we decided it was the best way to move the project forward.

The new organisation structure looks like this:

<img width="442" alt="Screenshot 2023-02-15 at 13 51 02" src="https://user-images.githubusercontent.com/42236514/219045710-c0a838e5-9787-49c9-a97c-5f0ec38f5e50.png">

 
This change puts the onus on us to make changes to the Core and London platforms, rather than on our partners to have to adapt to fit in with this new structure.

**Moving Forward**
The new structure is intended to make easier to customize local platforms while minimising the divergence in codebases between project and allowing certain new features to be merged back into the core platform. Ideally, all CCRP projects should be forked from the new Core repository and should contribute any useful features back to the Core Platform.

We encourage all Colouring Cities projects to implement new city-specific things by modifying the colouring-core repository via pull requests and configuring it locally, rather than making changes locally and diverging from the core repository, where possible. The aim of the restructure is to minimise the amount of duplicate effort and city-speicifc code in each project, and to ensure that new developments and features can be shared with all CCRP members.

Please report and/or submit Pull Resuests about any London-specific things that you find in the code, so that they can be moved into the new configuration file system (see other document attached to this email for details).

**Possible Problems**
We do not expect these changes to cause any technical problems, beyond some minor confusion. Projects previously forked from Colouring London automatically update on GitHub, and their relationship with the core repository will be preserved.
There may be some issues, however. For example, you may have cloned the old ‘colouring-london’ repository using GitHub Desktop. In that case, the application may now point to the new ‘colouring-london’ repository instead of automatically updating to point to ‘colouring-core’.
 
Please ensure that any links and references in your code, documentation and applications are updated to reflect this new structure. Also, please double-check that you are using the correct repository before checking in any code.

**Feedback**
If you experience any issues with the new organisation structure, feel free to give us feedback using the discussion features on GitHub or create an issue.

### Colouring Cities core updates

As part of the transition from the Colouring London prototype to the expanding Colouring Cities Research Programme (CCRP), we have decided to implement some changes to make it easier for other projects to create and customise their own Colouring Cities platform.
The first stage of this process has been the addition of a new config file, used to specify certain elements of the Colouring Cities 
interface. These changes have now been deployed on the new 'colouring-core' and 'colouring-london' repositories.

### Using CC-Config
To customise the site, you will need to edit the file “app/src/cc-config.json” and modify the text strings (red in the example below) and the values (shown in green below) to customise the Colouring Cities interface. 

<img width="489" alt="Screenshot 2023-02-15 at 13 26 04" src="https://user-images.githubusercontent.com/42236514/219040382-8baee5bf-0604-4bb8-9afe-55f074e77465.png">

For example, changing the "cityName" from "London" to "[Your City Name]" will replace the logo and other properties across the entire site to use your city name instead of London. 
You are also encouraged to update your githubURL to refer to your specific version of the project on GitHub. Also, please update the privacyStatement to inform users how their data will be stored (and what safeguards are in place). 


### More Features/Documentation Coming Soon
We will add new features and more information to the Colouring Cities Core Platform repository documentation as soon as possible. You can find this here:
https://github.com/colouring-cities/colouring-core 
If you have any questions, comments or suggestions about this feature, feel free to use the discussion facilities available on GitHub. 
 
Using/Modifying CC-Config in your Colouring Cities Code
For Developers, Software Engineers and advanced users, here is a more detailed overview of how the CC-Config features work.
The CCConfig code is defined in app/src/cc-config.ts and contains all of the variables that can be used in your code.


<img width="425" alt="Screenshot 2023-02-15 at 13 26 12" src="https://user-images.githubusercontent.com/42236514/219040379-3eb91892-7d7b-4d85-86b0-7d3b6fe89bfd.png">

  
The value of these variables are defined in JSON format in app/src/cc-config.json

<img width="469" alt="Screenshot 2023-02-15 at 13 26 23" src="https://user-images.githubusercontent.com/42236514/219040372-de33f05f-5797-487a-b474-bbe26ac721ae.png">
 
And to use the cc-config parameters in your code, you will need to import the files using the following lines of code
import { CCConfig } from '../../cc-config';
let config: CCConfig = require('../../cc-config.json')


<img width="483" alt="Screenshot 2023-02-15 at 13 26 30" src="https://user-images.githubusercontent.com/42236514/219040367-c55b24be-d761-4313-8652-4c1827a5466a.png">
 

[Colouring Cities Configuration.docx](https://github.com/colouring-cities/manual/files/10743293/Colouring.Cities.Configuration.docx)

[Colouring Cities Core Platform.docx](https://github.com/colouring-cities/manual/files/10743294/Colouring.Cities.Core.Platform.docx)

***


##  General information on platforms and resources available


### **Diagram showing operation and data schema**

<img width="1166" alt="Screenshot 2023-02-15 at 11 20 12" src="https://user-images.githubusercontent.com/42236514/219035620-fe3c0955-ae74-486c-aa09-508a75d3d3bb.png">

_First iteration produced by Mateusz Konieczny Feb 2023_

***

### **Diagram showing CCRP content structuring**

<img width="882" alt="Screenshot 2023-02-20 at 18 18 17" src="https://user-images.githubusercontent.com/42236514/220177005-29a51c34-b589-4910-a8f5-00e32e10c10d.png">


### **Languages**
The main language used is TypeScript, with Python scripts for some data preparation. The database uses PostgreSQL and repository also contains various SQL scripts used for setup.

***

### **Use of Colouring Cities domain name**
The Alan Turing Institute provides CCRP collaborators with access to domain name at no cost, with city/country.colouringcities.org is available to all partners. (colouringcities.org was purchased for the project in 2019). We can also and point domain names using research institution info - i.e. colouringathens.ntua.gr - to the same site.

***

### **Server and storage requirements**

Cloud services suggested for running a Colouring Cities application. 

**Virtual Machines** 

For Colouring London, we use Microsoft Azure and find that the “burstable” instances are cost-efficient because the site sees uneven usage and goes through relatively quiet periods. 

B series: https://docs.microsoft.com/en-us/azure/virtual-machines/sizes-b-series-burstable 

For development, we use local desktops or laptops. 

The current setup runs everything in a single virtual machine: 

    NodeJS application 

    PostgreSQL database 

    Nginx reverse proxy server 

For internal demonstrations and testing, we have a “dev” virtual machine (B2s) which we only run for perhaps a few days in a month. 

For deployment, we have a “staging” virtual machine (also B2s) which runs the latest version of the code, and can be used for testing before making an update live. 

B2s specification: 

    2 cores 

    4GB RAM 

    30GB disk 

For live, we have a “production” virtual machine (B4ms). 

    4 cores 

    16GB RAM 

    32GB disk 

    additional 256GB disk attached for local storage of backups and data extracts, before moving these to long-term blob storage 

**Blob Storage** 

Blob storage (Azure blob storage, Amazon S3 Simple Storage Service) is used for long-term storage of database backups and data extracts. This is a pay-what-you-use service with no need to specify storage space or bandwidth up front, and no practical limits on storage capacity (up to 5PiB).     

**Pricing** 

The pricing calculator is useful for estimates: https://azure.microsoft.com/en-gb/pricing/calculator/ 

A similar setup to the one described above on Azure would budget at around GBP 150-200 per month. The virtual machines are the largest component of that cost – the smaller B2S instances should be sufficient to start with, and 40-60% discounts are available if you can commit to a contract for a year or three years. 

Other cloud providers have very similar services for similar prices. 

***

**Translation tools**
ADD

***

## **Number of edits info**
Information on edit numbers can most quickly be retrieved by CCRP teams from leaderboards (top 100, all time): https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fcolouring.london%2Fleaderboard.html&data=05%7C01%7Cphudson%40TURING.ac.uk%7C40523e8883874885524308daef198821%7C4395f4a7e4554f958a9f1fbaef6384f9%7C0%7C0%7C638085190187922163%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=1sq1ctZtHfI4m5YgSKQLcWltPLIvMmzmQV4LcmGwiLU%3D&reserved=0 and pop the numbers in a spreadsheet.

See also https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fcolouring-cities%2Fcolouring-london%2Fissues%2F1020&data=05%7C01%7Cphudson%40TURING.ac.uk%7C40523e8883874885524308daef198821%7C4395f4a7e4554f958a9f1fbaef6384f9%7C0%7C0%7C638085190187922163%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=VpR2JJfP73imf9jpuRhyTtS4vb5wjkMLCBTTsof0TY4%3D&reserved=0

Once tagged edits should ideally be split on the Leaderboard into i) Open bulk uploads from official sources, 2) streamed form official sources, 3) manually entered/crowdsourced, 4) automated using inference. 

***

## **Sign up, Personal data and data security for Colouring London**
* Separate sign ups are required for Colouring London editing, and for the Mailgun Disussion thread.
* For  Colouring London editing, users are actively discouraged from providing the CCRP with personal data. Users are not required to add personal information to use the site. The site is free to view. For those wishing to edit, only a username and password are required. The email address is optional. If provided this allows us to send the user an email to reset their password if they forget it, and in exceptional circumstances  contact a user directly if it looks like they are misusing the site, for example to let them know if we plan to disable or remove their account.

* The email address is stored in a database which can only be accessed from within the local network of the Colouring London application server, which is only accessible to select developers working on the project. Users of the Colouring London site can only access their own information (there is no "admin panel" or other kind of user with special access) and connect to the site using standard HTTPS encrypted communications. Documentation of crypt and gen_salt used can be found [here]( https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.postgresql.org%2Fdocs%2Fcurrent%2Fpgcrypto.html%23id-1.11.7.37.8&data=05%7C01%7Cphudson%40turing.ac.uk%7C1639c688fecc4ae7704908daef372d97%7C4395f4a7e4554f958a9f1fbaef6384f9%7C0%7C0%7C638085317507168086%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=HLtHPbbLfasD2N3SKBmvQ515bGBzz%2FoabV0GbwFPgq0%3D&reserved=0). 

Add info on: Can Turing provide email addresses to support communication with stakeholders e.g. team@colouring.athens or athens@colouring.cities and/or dataprotection@colouring.athens?
Are there any alternatives to Mailgun that are recommended and free?

***

## **Backups**
ADD


## **Downloads**
ADD

***

## Data accuracy and verification 

 Verification relates to current edits only. Where an entry is verified 5 times but then is replaced by a new edit/entry the old enrty and associated verifications will be stored under 'edit history' and verifications for the new edit only displayed (PH). However we should in fact have a system where if the current edit is overwritten with a new edit that matches an historical one, then the old verifications should also be restored with one extra verification also added for the original editor's entry. For further information on accuracy and verification see: ADD Manual link

***

## **Open Licences**
The process of granting open licences is essential to give users of the platform, and GitHub, the right to share, use and build on open data and open code respectively. Recommendations for open data and open code licences were made in 2016 by Tom Russell. 

For open data platforms, open licences are required for both data and for software. In terms of data sharing, owing to the fact that built environment stakeholders span the private, public and third sectors, open licences need to ensure third party use, to permit innovative collaborative working with commercial firms. All open data generated by Colouring London were therefore released under an OKF Open Database Licence (ODbL). This type of licence is also used by OSM (OpenStreetMap Wiki, 2021d). It is similar to the Creative Commons CC BY licence, but is designed for databases rather than individually collected records (Creative Commons 2021). It allows users to copy, distribute, transmit and adapt data, as long as Colouring London and its contributors are credited. To maximise openness, the licence requires that data can be altered or built on and that the result may only be distributed under the same licence type. 

Information on Colouring London’s ODbL licence is provided on the [Contributor Agreement page](https://colouringlondon.org/contributor-agreement.html)).  The Contributor Agreement also states that data sources need to be included where possible to improve accuracy. This ODbL agreement, like the Code of Conduct, has to be accepted on the platform’s sign-up page, along with the Data Accuracy Agreement (see below), before users can edit data. The latter agreement was considered necessary by the author to protect host institutions against claims relating to data inaccuracy.

Copyright on Colouring London open code, released via GitHub, is shared among all contributors and licenced under a GNU General Public Licence (GPL), version 3 or later.  This is a commonly used open software licence published by the Free Software Foundation. It was selected by Russell as it ensures that code can be reproduced at no cost and allows end users the freedom to run, share and modify the software, provided that the source is credited and that the code is released on the same or equivalent licence terms. 

(Open data licences were first released in 2002 by Creative Commons, a non-profit organisation in the US (Creative Commons 2021). 
Creative Commons (CC) licences provide flexibility for authors (and can include options for non-commercial or commercial use). These also help protect users from copyright infringement. The most permissive is the CC BY licence. In 2014 CC licences were approved by the Open Knowledge Foundation (OKF) (Open Knowledge Foundation 2021b and 2021c), founded in the UK in 2004 to promote open knowledge. These conform to the OKF’s open requirement which states that data must be available at no more than reproduction cost, accessible in easily modifiable form, be able to be reused, redistributed and mixed with other data, and must not discriminate against fields of endeavour, people or groups (ibid.). 





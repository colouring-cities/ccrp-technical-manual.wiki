Welcome to the Colouring Cities Research Programme (CCRP) Technical Manual. 

This wiki is intended as a centralised repository of all the technical information and documentation that software engineers need to know about the CCRP and its codebase, including how to get started with your own version of the Colouring Cities platform, how to import data, and what new features are being co-developed by CCRP international academic partners to improve the system.

The Manual is a live document to which CCRP RSE's have access to, to enable new findings to be recorded and to help platform partners come on board. Monthly Informal International Research Software Engineering meetings, Chaired by Concordia University, are also offered where key technical problems and plans are discussed. 

This is the manual for the main CCRP platforms. There is [a separate wiki/manual](https://github.com/colouring-cities/impact-studies/wiki) for the Impact Studies site._

## Overview
Each Colouring Cities platform consists of a Web Application and PostgreSQL Database, which are typically hosted together on a Virtual Machine, i.e. on Microsoft's Azure platform. 

![image](https://github.com/user-attachments/assets/2257ae5f-805f-4444-9e6f-50ba774f3c45)

Every platform is created as a fork from the Colouring Cities Core Platform, allowing everyone to use the same customisable core codebase to quickly get their platform up and running. Forks of the Core Platform can then be customised to a certain extent for use in different cities/countries/regions, however the main purpose of the academic programme is to create branded, standardised networked open spatial databases for countries that, critically,  facilitate cross country analysis. Users can also contribute to the development of Core Platform, allowing new features to be pushed to the main fork and used by everyone in the CCRP.

![image](https://github.com/user-attachments/assets/64767904-7ae5-424d-b1dd-0093d0f6ab92)

Below, you will find [instructions](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Home/_edit#platform-setup-and-deployment) for how to configure the server, set up the database, import building footprints and everything else you need to get started with Colouring Cities.

## CCRP Onboarding
We have an onboarding process for new Colouring Cities Platform partners joining the project.  

The Core team will set up everything on [GitHub](https://github.com/colouring-cities), including creating a fork of [the Core platform](https://github.com/colouring-cities/colouring-core) and adding users to a [Team](https://github.com/orgs/colouring-cities/teams/ccrp-country-teams) for your country/institution, so you have access to everything they need to get started.  

We then have a series of [step-by-step instructions](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Setting-up-a-local-development-environment) that you can use to initialise and customise a local development environment, [import building footprints](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Importing-Building-Footprints) and then deploy your local version of the platform.

* This page has more information about the [onboarding process](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Onboarding)

## Platform Setup and Deployment
We recommend that new partners get started by creating a local development environment, which can be used to configure the platform and then be used to develop and test new features. Once the platform is ready for deployment, we recommend setting up a Staging Site, so that multiple users can test the application in a safe testing environment, before finally deploying to a Production Site, which is the live version of the platform that is publicly accessible to your users.

![image](https://github.com/user-attachments/assets/7b02300e-dd30-4136-bd67-81d6720b07f3)

The CCRP currently offers two options to help you get started with the Colouring Cities platform. 

Partners should set up the platforms themselves by following our [step-by-step guide](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Platform-Setup-and-Deployment), which includes information on setting up and configuring development and production environments, as well as access to a colouringcities.org domain name and importing building footprints. This is also a good way to introduce engineers to how the platform works.

## How the CCRP Network works
An introduction to the CCRP Platform network.

* [How does the Colouring Cities system work?](https://github.com/colouring-cities/ccrp-technical-manual/wiki/How-does-the-system-work)
* [Codes of Conduct](https://github.com/colouring-cities/manual/wiki/F2.-PROTOCOLS-&-CODES-OF-CONDUCT)
* [Ethical Framework](https://github.com/colouring-cities/manual/wiki/ETHICAL-FRAMEWORK)
* [CCRP RSE protocols](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Technical-protocols)
* [Recommended Protocols and Best Practices](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Recommended-Protocols-and-Best-Practices)
* [Open Licences](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Open-Licences)

## GitHub
We use GitHub as our main platform for managing the CCRP. The [Colouring Cities GitHub Organisation](https://github.com/colouring-cities) is host to the code for The Core Platform, Colouring Britain and the other Colouring Cities platforms. It is also the home of the CCRP manuals, the [Impact Studies site](https://colouringcities.org/impact-studies) [[Repo](https://github.com/colouring-cities/impact-studies)] and the [ColouringCities.org](https://colouringcities.org/) homepage [[Repo](https://github.com/colouring-cities/colouring-cities.github.io)].

![image](https://github.com/user-attachments/assets/28b4f3d0-7bde-489f-a83e-a23b08f4642a)

### The Colouring Cities Core Platform
Colouring Cities is built around the Colouring Cities Core Platform, which is a repository containing the majority of the code used by all Colouring Cities platforms. All platforms are created ('forked') from the Core Platform. This code can then be easily configured to create a Colouring [City Name/Country Name] platform. We also encourage all of our partners to contribute to the Core Platform, for example, if they develop any new features that would be of use to the rest of the CCRP.

### Keeping the Platforms up-to-date
We recommend that engineers regularly synchronise their code with the Core Platform. Please follow these [Step-by-step instructions](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Synchronising-changes-between-the-Core-Platform-and-your-codebase) on how to do this.

### Organisation structure and Account Management
* [GitHub Organisational Structure](https://github.com/colouring-cities/ccrp-technical-manual/wiki/GitHub-Organisational-Structure)
* [GitHub Accounts](https://github.com/colouring-cities/ccrp-technical-manual/wiki/GitHub-Accounts)

## CCRP International RSE Group
Information on current and past CCRP research software engineers and RSE job specs.

* [Who's involved?](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Who's-involved%3F)
* [Technical History 2017‐](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Technical-History-2017%E2%80%90)
* [RSE job spec & tips for creating sustainable teams](https://github.com/colouring-cities/ccrp-technical-manual/wiki/RSE-job-spec-&-tips-for-creating-sustainable-teams)
* [RSE Group Monthly meetings](https://github.com/colouring-cities/ccrp-technical-manual/wiki/RSE-Group-Monthly-meetings)

## Troubleshooting
Guides to support Colouring Cities platform development and how to fix some common issues.

* [Troubleshooting common issues](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Troubleshooting)

## New features in development
Information on new technical features being worked on within or across countries.

* [Feedback loops between data capture methods](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Feedback-loops-between-data-capture-methods)
* [Automatic verification of academic emails](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Automatic-Email-Verification)
* [Data Model second-stage development](https://github.com/colouring-cities/ccrp-technical-manual/wiki/data-model-discussions)
* [Translation Tools](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Translation-Tools)
* [Mobile functionality/interface](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Mobile-Functionality)
* [Bulk upload tool](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Bulk-Upload-Tool)
* [Showcase Section](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Showcase-Section)
* [Global database search facility](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Global-Database-Search-Facility)
* CCRP International Webpage and Dashboard

## Demo Video Development
We have limited support for creating demo videos and screenshots of a Colouring Cities platform before development starts, i.e. to create a proof of concept as part of a grant application.

* [Demo video development](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Demo-Videos)
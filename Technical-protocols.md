
## General protocols
These should be read and agreed to by all members of technical teams: 
* CCRP Ethical frameowrk and ethics policies can be found [here](https://github.com/colouring-cities/manual/wiki/F1.-ETHICAL-FRAMEWORK-and-ethics-policies)
* CCRP General protocols for academic partners, and codes of conduct, can be found [here](https://github.com/colouring-cities/manual/wiki/F2.-PROTOCOLS-&-CODES-OF-CONDUCT)


***


## Specific technical protocols

Could CCRP technical group members comment on the potential adoption of Matrix protocols below?- many thanks: 

Matrix is an open protocol for decentralised, secure communications.

"**Matrix Manifesto**

_We believe:_

    _People should have full control over their own communication._
    _People should not be locked into centralised communication silos, but instead be free to pick who they choose to host their communication without limiting who they can reach._
    _The ability to converse securely and privately is a basic human right._
    _Communication should be available to everyone as a free and open, unencumbered, standard and global network._
    _As Matrix evolves, it's critical that the Matrix.org Foundation team members remain aligned on the overall philosophy of the project, particularly in more subjective areas. The values we follow are:_

    _Supporting the whole long-term ecosystem rather than individual stakeholder gain._
    _Openness rather than proprietary lock-in._
    _Interoperability rather than fragmentation._
    _Cross-platform rather than platform-specific._
    _Collaboration rather than competition._
    _Accessibility rather than elitism._
    _Transparency rather than stealth._
    _Empathy rather than contrariness._
    _Pragmatism rather than perfection._
    _Proof rather than conjecture._

_Patent encumbered IP is strictly prohibited from being added to the standard._

_Making the specification rely on non-standard/unspecified behaviour of other systems or actors (such as SaaS services, even open-sourced, not governed by a standard protocol) shall not be accepted, either_".

For further information see [The Matrix.org Foundation](https://matrix.org/foundation/about/)


***



## New security and privacy check list 

This draws from and adds to the ODI's data ethics canvas

<img width="1196" alt="Screenshot 2023-06-07 at 16 01 45" src="https://github.com/colouring-cities/manual/assets/42236514/2e61c17f-cec5-4158-9160-8e71c22df9aa">

*    1. Checklist for features in core code that should be in place to prevent the following:

  **      a) Upload of personal data (other than emails for password reset)**
           * Is the user email the only personal data collected and is it only used for password reset?
           * Are protections for emails still sufficient?
           * Are emails verified? **needs to be implemented asap **

  **      b) Upload of restricted data**
           * Are crowdsourcing protocols in place which state data sources must be checked for open access permissions, and restricted or 
             malicious data not permitted - these are agreed to on edit sign up?
           * Does crowdsourcing only permit manual copy and paste building by building?
           * Are all bulk uploads moderated by academia via the CCRP's decentralised national model
           * How are passwords for academic moderation secured

  **      c) Upload of derived data that constitutes restricted data**

  **      d) Upload of spatially located inappropriate/malicious text about occupants in free text boxes?**
            * Have all text boxes been blocked. Are only yes/no options or dropdowns available?
            * How should 'Building name' be dealt with?. At present wikipedia link sought for well known buildings 

  **      e) Upload of inappropriate/malicious source links?
           * Has the CCRP https prefix been checked to be required on all subcats?
           * Can we do more to check weblinks?

  **      f) Upload of poor quality data?
           * Has the requirement of 'Source type' and 'Sources' been added to any subcategory to prevent unreferenced data
           * Is the edit history easily accessible?
           * Is the last edit visible?
           * Is the verification button active?
           * Should the last edit be able to overridden if multiple verifications exist? We need method of brining most reliable data to the
             top 

       d) Limitation of data?

    Limitations in data sources: Data accessibility will vary in each country, the use of computational approaches combined with crowdsouring and live streaming is designed to enable countries to help create draft datasets ;

    Ethical and legislative context: In the European context, relevant legislation relates only to the General Data Protection Regulation (GDPR). Clearer international guidelines relating to the release and visualisation of geospatial data involving individuals' homes are required. The CCRP works to support the development of such guidelines through its 'Ethical framework' and 'Protocol' pages. The CCRP's ethical framework is influenced by data collection principles listed under 'Overall Purpose' above. The CCRP prioritises the security and privacy of platform users and building occupiers over data release and develops interfaces that assist platform users in accessing data, improving and enriching datasets, and assessing data reliability and fitness for purpose;

    Ongoing implementation/Reviews and iterations: CCRP platforms are permanent resources designed to develop organically over time. Improvements to core code are co-worked on by CCRP academic partners and are informed by stakeholder testing at country level. (All protocols and ethics agreements will in future be integrated into the core code base so that additions to these can be more easily consulted on and integrated into code bases for all international platforms). Feedback on improvements may also be submitted on GitHib or via 'Discussion' fora on individual CCRP plarforms;

    Reasons for using the data: CCRP data collection is limited to data that has been identified by the CCRP as being necessary for research, practice and/or education purposes relating to improvement of the quality, efficiency, sustainability and resilience of national building stocks and/or that support UN Sustainable Development Goals. This includes use in areas such planning, housing, energy reduction, heritage and health.

    Positive effects on people: CCRP data is designed to support multiple sectors and disciplines as well as local communities in meeting net zero goals, and in collectively improving the quality, efficiency, sustainability and resilience of building supports to improve economic opportunities and health and social welfare. A showcase section is being built to aid tracking of data applications and their impact;

    Negative effects on people: Constant vigilance is required when dealing with geolocated data relating to individual's homes - with these comprising in the UK for example over 93% of properties). Platforms are designed so that personal information relating to individuals or to the private spaces within homes, cannot be uploaded or released. Data on the interiors of homes are not released other than non-personal information such as floor space and number of bedrooms which are publicly released within government datasets. CCRP platforms are managed only by academic institutions, where checks are in place to ensure high standards of ethical behaviour. For further information see 'Policies' below.

    Minimising negative effects: Steps taken to minimise harm include: prioritisation of the safety and security of platform users and building occupiers in all design decisions; inclusion of features to control type of data uploaded; risk assessment for all categories of data collected; maximising multi-stakeholder input and eyes on datasets through diversity of data capture methods; co-development of platforms with international academic partners; moderating bulk uploads through national academic networks; required signing of clear protocols, codes of conduct and/or data accuracy and use agreements, by participants, prior to platform use;

    Engagement with people: The CCRP is a collaborative maintenance initiative built and maintained with specialist stakeholders including citizens. A range of data capture methods, including crowdsourcing and automated approaches, and features are integrated to maximise diversity in audience participation and engagement of stakeholders in data contribution, enrichment and verification. The CCRP academic network model is designed to maximise knowledge sharing public feedback and consultation to enable collective improvement of platforms;

    Communicating purpose & Openness and Transparency: All information on the CCRP's objectives and methods, and partners are published in its Open Manual under an open MIT licence;

    Sharing data with others: All CCRP code, data and methods are released under [open licences](https://github.com/colouring-cities/manual/wiki/C1.-Protocols,-code-of-conduct-&-open-data-sharing-agreement#open-licences).
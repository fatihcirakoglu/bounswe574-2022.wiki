# SWE-574 Project Scope

LetsColearn application is a web platform which creates a co-learning platform that connects the people who wants to teach anything to the people who like learning new things. This platform will completely have a organic process that means there will be no assessment of the content that is being teached by some body, in other means, users of the platform will determine the quality of content that is shared on the platform. So, users will score the content and provide useful feedbacks. So, the main aim of this application is to gain best information from one user to other users and inspire people to share valuable information on any topic.

- **FR**: Functional Requirement
- **NFR**: Non Functional Requirement

## Requirements Specification

|Category|Requirement ID|Requirement Type|Requirement Pattern  |Requirement Definiton|Status(%)|
|-|----------|-------|---------------|-----------------|-------------|
Admin| REQ-1 | FR | Ubiquitous | LetsColearn application shall have an admin user|100|
Admin| REQ-2 | FR | Ubiquitous | LetsColearn shall have an admin page for configuring settings of application|100|
Admin| REQ-3 | NFR | Ubiquitous | Users shall be able to report inconvenient content on the system|0|
Admin| REQ-4 | NFR | Ubiquitous | Admin user shall have rights for removing inconvenient content|100|
Auth| REQ-5 | FR | Ubiquitous | LetsColearn shall enable users to register on the system via email|100|
Auth| REQ-6 | NFR | Ubiquitous | LetsColearn shall request password twice during registration|100|
Auth| REQ-7 | NFR | Ubiquitous | LetsColearn shall request topics of interest during registration|0|
Auth| REQ-8 | FR | Ubiquitous | LetsColearn shall enable users to login on the system via email|100|
Content| REQ-9 | FR | Ubiquitous | Users shall be able to create a learning space to share some content on the system|100|
Content| REQ-10 | FR | Ubiquitous | New course content creation page shall display a drop-down menu for topic selection|100|
Content| REQ-11 | FR | Ubiquitous | New course content creation page shall display a form on the page for content creation|100|
Content| REQ-12 | FR | Ubiquitous | Content creation page shall include image upload, hashtag entry and submit button|100|
Content| REQ-13 | FR | Ubiquitous | External videos shall be embeddable in content page|100|
Content| REQ-14 | FR | Ubiquitous | LetsColearn shall enable users to share text content on the pages|100|
Content| REQ-15 | FR | Ubiquitous | Users shall be able to ask questions on created resources in the system|50|
Content| REQ-16 | FR | Ubiquitous | Users shall be able to create annotations for the content of courses and learning spaces|0|
Content| REQ-17 | FR | Ubiquitous | Users shall be able to delete his/her created learning spaces|0|
Content| REQ-18 | FR | Ubiquitous | Users shall be able to delete his/her created courses|0|
Gdpr| REQ-19 | NFR | Ubiquitous | LetsColearn shall not violate GDPR compliances|100|
Infra| REQ-20 | NFR | Ubiquitous | LetsColearn shall be available in worldwide|100|
Infra| REQ-21 | NFR | Ubiquitous | LetsColearn shall be available 7/24|100|
Language| REQ-22 | NFR | Ubiquitous | LetsColearn shall support interface in only English language|100|
Language| REQ-23 | NFR | Ubiquitous | LetsColearn shall support content in only English language|100|
Main Page| REQ-24 | FR | Ubiquitous | LetsColearn shall include a search box on top of main page|100|
Main Page| REQ-25 | FR | Ubiquitous | LetsColearn shall display trending topics |0|
Main Page| REQ-26 | FR | Ubiquitous | LetsColearn shall display login, register, FAQs and help buttons on top right side|100|
Main Page| REQ-27 | FR | Ubiquitous | LetsColearn shall display a footer at the bottom of main page|0|
Main Page| REQ-28 | FR | Ubiquitous | Main page shall display most popular hashtags|0|
Main Page| REQ-29 | FR | Ubiquitous | Main page shall display learning spaces according to topics of interest of logged in user |0|
Main Page| REQ-30 | FR | Ubiquitous | Main page shall display learning spaces with highest scores for guest user|0|
Profile Page| REQ-31 | FR | Ubiquitous | LetsColearn shall show favorite learning spaces of user on profile page after|0|
Profile Page| REQ-32 | FR | State Driven| LetsColearn shall navigate user to profile page when user clicks profile page|100|
Profile Page| REQ-33 | FR | Ubiquitous | LetsColearn shall create a user profile on the system for each user|100|
Profile Page| REQ-34 | FR | Ubiquitous | User profiles shall include badge, name, photo, his/her created learning spaces, joined learning spaces, topics of interest|30|
Profile Page| REQ-35 | NFR | Ubiquitous | Users shall be able to configure their topics of interest on their profiles|0|
Profile Page| REQ-36 | NFR | Ubiquitous | Users shall be able to delete his/her membership on the system|0|
Rating| REQ-37 | FR | Ubiquitous | Users who created contents shall be scored by other users that will define user's badge|0|
Rating| REQ-38 | FR | Ubiquitous | Users shall be able to rate contents and users on the system|0|




























































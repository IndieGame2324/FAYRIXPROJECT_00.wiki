# Fayrix Accessibility Toolbox Website
Version 1.0 Approved by _Angel Santiago-Lopez & FAYRIX_

Made for Requirements Engineering & Analysis (CEN 3073) Course at FGCU 

Date Published: May 1, 2023

# Table of Contents
1. Introduction

   1.1 Purpose

   1.2 Scope 

   1.3 Product Overview

       1.3.1 Product Perspective

       1.3.2 Product Functions 

       1.3.3 User Characteristics 

       1.3.4 Limitations 

   1.4 Definitions 

2. References 

3. Requirements 

   3.1 Functions 

   3.2 Performance Requirements 

   3.3 Usability Requirements

   3.4 Interface Requirements 

   3.5 Logical Database Requirements 

   3.6 Design Constraints 

   3.7 Software System Attributes 

   3.8 Supporting Information

4. Verification 

5. Appendices 

   5.1 Assumptions and Dependencies 

   5.2 Acronyms and Abbreviations 

# 1. Introduction 
## 1.1 Purpose 
The purpose of the software specified for the accessibility toolbox is to provide a set of tools and resources that can be used in the website. It is intended to help ensure that websites are accessible to all users, regardless of their disabilities or impairments. 
## 1.2 Scope 

Product Name: Accessibility Toolbox for Fayrix 

a) The accessibility toolbox will require tools such as HTML and JavaScript to build the user interface/functionality of the web application. And tools like accessibility checkers, testing tools, and code validators will be great to help developers in identifying accessibility issues and suggest solutions. Also content management system(CMS) is used to manage the website and ensure that it is accessible. In parallel to following web content accessibility guidelines(WCAG) and regulations to ensure all users are treated equally. 

b) The accessibility toolbox will ensure that the website are accessible to all users, regardless of their disabilities or impairments. With features like contrast, saturation, text to speech, font size, and keyboard accessibility. The color contrast and saturation will help those with color blindness to see the website clearly. While those who are blind, are provided with the option of text to speech. And the keyboard accessibility is option for those with physical impairment. 

c) The application of the accessibility toolbox is to ensure users have an improvement accessibility while navigating through the website. With a goal of keeping up with the latest accessibility guidelines and standards. The objectives are to increase awareness of web accessibility, inclusiveness for all users, and a standard that all website could follow. Then the benefits of the application include improved accessibility for users with disabilities/impairments, increased usability and user experience for all users, and compliance with accessibility regulations and standards. 

d) It is consistent with similar statements in higher-level specifications of the system, such as the outlines of functionality and features of web application. The system requirements specification defines the user/system requirements which includes performance, security, and usability requirements. 

Out of Scope: Some features may not have adjustability when released. An example is being able to change the saturation manually with a scroll bar. Another is English will be the first available language, browser translation may not 100 accurate.  

## 1.3 Product Overview -- after done with other include diagram 
### 1.3.1 Product Perspective 
The accessibility toolbox is an independent software product. It's primary relationship is with other related products such as web browsers, web content management system, and assistive technology software.

a) SYSTEM INTERFACES: The accessibility toolbox should interface with other systems and tools as required. This includes content management system, web development tools, and other software products. It will interact with the website to change the design in order to adjust to the users needs. Also that it must work on mobile web browsers as well.
  
b) USER INTERFACES: The accessibility toolbox should have a user interface that is easy to use and accessible to all users. It is designed with accessibility in mind and follow best practices for usability and user experience. 

c) HARDWARE INTERNFACES: The accessibility toolbox is compatible with standard hardware configurations and should not require any specialized hardware. To ensure that all users have access to the toolbox.
 
d) SOFTWARE INTERNFACES: The accessibility toolbox can interface with other software products and designed to work seamlessly with other tools and software used in web development.
 
e) COMMUNICATION INTERFACES: The accessibility toolbox require communications interfaces to exchange data with other system or tools. 

f) MEMORY: The accessibility toolbox is designed to operate within memory constraints of the target platform.

g) OPERATIONS: The accessibility toolbox is designed to operate efficiently and without errors. But if errors persist then the toolbox contain a feedback/report for the toolbox. 

h) SITE ADAPTATION REQUIREMENTS: The accessibility toolbox is adaptable to a wide range of websites and web development workflows, and designed to support customization and configuration to meet the needs of different users. 
### 1.3.2 Product Functions ---if time show a demonstra
The accessibility toolbox will allow users to gain access to the features by two ways. One being the bottom left corner and one at the task bar. A function includes opening the toolbox and being displayed with different features. From here you can select the features that best suites your impairment like color contrast. The user can click on the color contrast 3 times and it will change with 3 options : invert, light, and dark. The user can simply exit through the exit button and it will save. Or click the reset button to get default settings. The features include contrast, saturation, text to speech, font size/bold, and in depth features for some. In addition, multiple functions can be used at once to suite all of their needs and another function is the feedback/report. Which lets the owners about features that needs to be resolved. Another features is the administrative control that allows developers to gain control and update the features of the system. 
### 1.3.2 User Characteristics 
The individuals with disabilities or impairments who need accessibility accommodations for website will be accommodated. Also the web developers who want to learn about and implement best practices will be great. As they can learn how and where to best target. Then the product manager/owner would want to ensure their websites are accessible and inclusive to all users. Another would be advocates who want to share about us or use as resource. Lastly, government and organizations with legal requirements to ensure website accessibility for all users. These are the groups of the product that can influence the system and what is their take on it.
### 1.3.4 Limitations 
a) REGULATORY POLICIES: The accessibility toolbox must adhere to all relevant regulations and standards related to web accessibility, including the Americans with Disabilities Act (ADA), Web Content Accessibility Guidelines (WCAG), and Rehabilitation Act. 

b) HARDWARE LIMITATIONS: The accessibility toolbox must be able to operate on a variety of hardware configuration, including desktop computers, laptops, tablets, and smartphones and must conform to the technical specifications of these devices. 

c) INTERNFACES TO OTHER APPLICATIONS: The accessibility toolbox will need to interface with the web browsers and screen readers to ensure that it is fully accessible to all users.

d) PARALLEL OPERATION: The accessibility toolbox must be able to operate in a parallel computing environment if required and must support parallel processing. 

e) AUDIT FUNCTIONS: The accessibility toolbox must provide audit functions that allow administrators to monitor user activity and system performance, and generate reports.

f) CONTROL FUNCTIONS: The accessibility toolbox must provide functions that allow administrators to manage user permission, configure system settings, and perform other administrative tasks. As well to update the system itself.

g) HIGHER-ORDER LANGUAGE REQUIREMENTS: The accessibility toolbox must be able to support multiple languages and character sets, including non-Latin alphabets. 

h) SIGNAL HANDSHAKE PROTOCOLS: The accessibility toolbox must support standard protocols such as XON-XOFF and ACK-NACK, to ensure reliable data transmission. 

i) QUALITY REQUIREMENTS: The accessibility toolbox must meet high standards of quality, including reliability, availability, and maintainability, to ensure that it can provide users with a consistent and dependable service. 

j) CRITICALITY OF THE APPLICATION: The accessibility toolbox may be considered critical to the success of an organization/project so it may require special measures to ensure its availability and reliability. And must perform if the website is down. 

k) SAFTEY AND SECURITY CONSIDERATIONS: The accessibility toolbox must be designed with safety and security in mind, and must include features to protect against unauthorized access, data breaches, and other security threats. 

l) PHYSICAL/MENTAL CONSIDERATIONS: The accessibility toolbox must take into account the physical and mental limitations of its users, and must be designed to be fully accessible to users with disabilities, including those with visual impairments, hearing impairments, and physical impairments. 
## 1.4 Definitions 
1. Americans with Disabilities Act (ADA): Civil rights law that prohibits discrimination against individuals with disabilities in all areas of public life. 
2. Web Content Accessibility Guidelines (WCAG): Is an internationally established set of guidelines designed to make web content more accessible to people with various impairments and devices used for browsing websites. 
# 2. References 
1. 15288:2015 6.4.2 Stakeholder needs and requirements definition process
2. [MITRE Systems Engineering Guide: Concept Development including Operational Needs Assessment](https://www.google.com/url?q=https%3A%2F%2Fwww.mitre.org%2Fsites%2Fdefault%2Ffiles%2Fpublications%2Fse-guide-book-interactive.pdf&sa=D&sntz=1&usg=AOvVaw0xcszODkLWL3diRlINOznN)
3. [Stakeholder Needs and Requirements ](https://www.google.com/url?q=https%3A%2F%2Fwww.sebokwiki.org%2Fwiki%2FStakeholder_Needs_and_Requirements&sa=D&sntz=1&usg=AOvVaw19Nin2bB1mkaMC8diCc828)
4. 29148-2018 Sections 7, 8, 9 and Annex B
5. [Concept of Operations ](https://www.google.com/url?q=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FConcept_of_operations&sa=D&sntz=1&usg=AOvVaw3bY4xnZqTE6SEIv5vivKb3)
6. [Fayrix](https://fayrix.com/)
# 3. Requirements 

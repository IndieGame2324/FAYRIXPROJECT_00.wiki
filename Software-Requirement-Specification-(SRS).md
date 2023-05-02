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

## 1.3 Product Overview 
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
### 1.3.2 Product Functions 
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
1. Input Requirements:

   1.1 The system shall accept user input through keyboard and mouse.

   1.2 The system shall support input through assistive technology devices, including screen readers, braille displays, and alternative input devices.

   1.3 The system shall support voice input through speech recognition technology.

2. Output Requirements:

   2.1 The system shall provide output in accessible formats, including text-to-speech, braille, and large print.

   2.2 The system shall provide visual feedback to users to indicate the status of actions and input.

   2.3 The system shall provide audible feedback to users to indicate the status of actions and input.

3. Functional Requirements:

   3.1 The system shall provide tools for users to customize the display settings, including font size, color, and contrast.

   3.2 The system shall provide tools for users to customize the input settings, including keyboard shortcuts and alternative input devices.

   3.3 The system shall provide a virtual keyboard that can be operated through a mouse or other input devices.

   3.4 The system shall provide tools for users to navigate through content, including headings, links, and tables.

   3.5 The system shall provide tools for users to adjust the speed of text-to-speech output.

   3.6 The system shall provide tools for users to adjust the volume and pitch of speech output.

   3.7 The system shall provide tools for users to magnify the display and adjust the magnification level.

   3.8 The system shall provide tools for users to zoom in and out of content.

   3.9 The system shall provide tools for users to adjust the display to accommodate color blindness and other visual impairments.

  3.10 The system shall provide tools for users to adjust the display to accommodate hearing impairments.

  3.11 The system shall provide tools for users to adjust the display to accommodate motor impairments.

4. Performance Requirements:

   4.1 The system shall respond to user input within 500 milliseconds.

  4.2 The system shall provide speech output with a minimum accuracy rate of 90%.

  4.3 The system shall be compatible with popular operating systems and web browsers.

  4.4 The system shall be able to handle a maximum of 100 concurrent users.

5. Security Requirements:

   5.1 The system shall authenticate users before allowing access to sensitive data.

   5.2 The system shall encrypt all sensitive data in transit and at rest.

   5.3 The system shall have access controls to restrict access to sensitive data to authorized users only.

6. Usability Requirements:

   6.1 The system shall have a simple and intuitive user interface.

   6.2 The system shall provide clear and concise instructions to users.

   6.3 The system shall have online help documentation available to users.

   6.4 The system shall provide error messages that are clear and understandable.

7. Compatibility Requirements:

   7.1 The system shall be compatible with popular screen readers and other assistive technology devices.

   7.2 The system shall be compatible with popular web browsers and operating systems.

   7.3 The system shall be compatible with common web technologies, including HTML, CSS, and JavaScript.

8. Documentation Requirements:

   8.1 The system shall have a user manual that provides detailed instructions on how to use the system.
 
   8.2 The system shall have technical documentation that provides information on how the system is designed and implemented.

   8.3 The system shall have release notes that provide information on changes made in each release of the system.

   8.4 The system shall have help documentation available within the application.

9. Accessibility Standards:

   9.1 The system shall conform to the Web Content Accessibility Guidelines (WCAG) 2.1 AA level.

   9.2 The system shall conform to the Americans with Disabilities Act (ADA) Section 508 requirements.

   9.3 The system shall conform to browsers.

## 3.1 Function 
A) VALIDITY CHECKS ON THE INPUTS: 
1. The software shall validate that all user inputs are in the expected format and within acceptable limits.
2. The software shall validate that all required fields are filled out before allowing the user to proceed.
3. The software shall validate that any uploaded files are in the expected format and within acceptable size limits.

B) EXACT SEQUENCE OF OPERATIONS: 
1. The software shall allow users to select from a list of available accessibility tools.
2. The software shall provide instructions on how to use each selected tool.
3. The software shall allow users to input or upload content to be processed.
4. The software shall process the input using the selected tool.
5. The software shall generate the output in the desired format.
6. The software shall provide the option to download or save the output.

C) RESPONSES TO ABNORMAL SITUATIONS, INCLUDING 
1. The software shall display an error message if the input is invalid or the tool cannot process the input.
2. The software shall allow users to retry or modify the input if an error occurs.
3. The software shall log any errors that occur for future reference.

D) EFFECT OF PARAMETERS: 
1. The software shall allow users to customize tool parameters where applicable.
2. The software shall provide default parameter values for each tool.
3. The software shall ensure that customized parameter values are within acceptable limits.

E) RELATIONSHIP OF OUTPUTS TO INPUTS, INCLUDING
1. The software shall preserve the original format of the input content where possible.
2. The software shall generate output that is accessible according to the selected tool.
3. The software shall provide an option to preview the output before downloading or saving.
4. The software shall allow users to specify the desired output format.
## 3.2 Performance Requirements 
Static numerical requirements may include the following: 

A) THE NUMBER OF TERMINALS TO BE SUPPORTED: 
The software should be able to support a minimum of 1 terminal and a maximum of 10 terminals. 

B) THE NUMBER OF SIMULTANEOUS USERS TO BE SUPPORTED: 
The software should be able to support up to 5 simultaneous users. 

C) AMOUNT AND TYPE OF INFORMATION TO BE HANDLED: 
The software should be able to handle various types of information such as text, images, videos, and audio files.

Dynamic numerical requirements may include the following: 

The software (Accessibility toolbox) should be able to handle a minimum of 100 transaction per hour and a maximum of 500 transaction per hour. And be able to process a minimum of 50 tasks per hour and a maximum of 250 tasks per hour. It should also be able to handle a minimum of 100MB of data to 500MB. And 95% of the transaction should be processed in less than 2 seconds. As well handle peak workloads during busy periods.
# 3.3 Usability Requirements 
The system shall show clear instructions to the users. So that the users is confident in finding the toolbox and how to enable or disable the features. And the system shall provide documentation that help users better understand the features and see that it follow guidelines. The system shall provide error messages if a function were to fail or user had enabled a wrong feature that suites. Finally, a simple user interface is great to eliminate complicated confusion on the features.
# 3.4 Interface Requirements 

INTERFACE 01 

a) Name of item: Keyboard strokes

b) Description of purpose: Allows the user to input keyboard commands to navigate the software.

c) Source of input: User input via computer keyboard.

d) Valid range, accuracy, and/or tolerance: Accepts any standard keyboard input. Valid range is dependent on the specific command being entered.

e) Units of measure: N/A

f) Timing: Input is processed in real-time as the user types.

g) Relationships to other inputs/outputs: Keyboard commands are used in conjunction with other inputs such as mouse movements or touch gestures.

h) Screen formats/organization: N/A

i) Window formats/organization: N/A

j) Data formats: Accepts standard keyboard input formats.

k) Command formats: Accepts standard keyboard commands such as letters, numbers, and function keys.

l) Endmessages: N/A

INTERFACE 02 Text to Speech 

a) Name of item: Text to Speech (TTS) Input

b) Description of purpose: Allows users to input text to be converted to speech output

c) Source of input: User input via keyboard, voice, or copy-paste from another document or application

d) Valid range, accuracy, and/or tolerance: No specific range, accuracy, or tolerance requirements

e) Units of measure: N/A

f) Timing: Text input is near-instantaneous, with conversion to speech output occurring within a few seconds

g) Relationships to other inputs/outputs: TTS output is sent to the Audio Output Interface

h) Screen formats/organization: Text input area may be displayed in a separate window or within the main application window

i) Window formats/organization: N/A

j) Data formats: Accepts text in a variety of formats, including plain text, HTML, and rich text format (RTF)

k) Command formats: N/A

l) End messages: N/A

INTERFACE 03: Voice Input Interface

a) Name of item: Voice Input

b) Description of purpose: Allows users to input commands and text via voice

c) Source of input: User's voice

d) Valid range, accuracy, and/or tolerance: Depends on the speech recognition technology used, but typically requires clear and distinct speech

e) Units of measure: N/A

f) Timing: Input recognition occurs within a few seconds of the user's speech

g) Relationships to other inputs/outputs: Voice input may be used in place of keyboard or mouse input for certain actions

h) Screen formats/organization: N/A

i) Window formats/organization: N/A

j) Data formats: N/A

k) Command formats: N/A

l) End messages: N/A

INTERFACE 04 

a) Name of item: Text alternative input

b) Description of purpose: Allows users to provide alternative text for images and non-text content

c) Source of input: User

d) Valid range, accuracy, and/or tolerance: None

e) Units of measure: None

f) Timing: Anytime

g) Relationships to other inputs/outputs: N/A

h) Screen formats/organization: Text box or area for user to input alternative text

i) Window formats/organization: N/A

j) Data formats: Plain text

k) Command formats: N/A

l) End messages: N/A

INTERFACE 05 

a) Name of item: Color selection tool

b) Description of purpose: Allows users to select colors for various elements in the user interface

c) Source of input: User input via mouse or touch

d) Valid range, accuracy, and/or tolerance: Colors should be distinguishable by users with different types of color blindness, such as red-green color blindness

e) Units of measure: N/A

f) Timing: Real-time

g) Relationships to other inputs/outputs: The selected color is used to modify the appearance of user interface elements, such as text or background colors

h) Screen formats/organization: The color selection tool should be clearly visible and accessible to the user, and provide adequate contrast with its background.

i) Window formats/organization: The tool should be organized in a way that is intuitive and easy to use for the user.

j) Data formats: The software should accept and process color values in various formats, such as RGB, HSL, or HEX.

k) Command formats: N/A

l) End messages: N/A

## 3.5 Logical Database Requirements 

Specify the logical requirements for any information that is to be placed into a database, including: 

a) Types of information used by various functions; 

Should include a detailed description of the types of information used by various functions. Which can include specifying the data elements, data types, and data structures required by each function.  Such as recent features used, feedback ID, save setting on certain features, etc.

b) Frequency of use;  

This includes how the information is updated or deleted. Such as the development team checking on users most used features or see where the report was made. 

c) Accessing capabilities; 

Includes specifying who has access to the data and under what conditions. The user don't have access to administrative level which is updating the system and certain features may require premium access(for more control/customizations). 

d) Data entities and their relationships; 

The user will be related to their frequent use features so once returned the settings is set in place. Other relation include users and feedback Which the project owner can see on where it needs improvement. 

e) Integrity constraints; 

Require users to select features that are reasonable to their needs. They can't input invalid features or set absurd settings. Don't have access to administrative.   

f) Data retention requirements.  

Will be stored in database until the system retires or if users want to delete their information. But if inactive for years then option for removal is possible.
## 3.6 Design Constraints 

Compliance with accessibility guidelines: The system design must conform to various accessibility guidelines, such as the Web Content Accessibility Guidelines (WCAG) 2.1 or Section 508 of the Rehabilitation Act, to ensure that users with disabilities can use the software.

Regulatory requirements: Depending on the location where the software is being developed and/or used, there may be regulatory requirements that the system must comply with, such as the Americans with Disabilities Act (ADA) in the United States.

Technology limitations: The system design may be constrained by the limitations of the technology being used. For example, the system may be limited in the types of assistive technologies it can support, or the amount of data it can process in a given timeframe.

Budget and resource limitations: The system design may be limited by budget or resource constraints, such as the amount of funding available for development or the availability of skilled personnel. Due to cost and budget. Must manage well. 

Time constraints: The system design may be constrained by time limitations, such as the need to release the software by a certain date or to meet project milestones within a specified timeframe.

Hardware and software compatibility: The system design may be constrained by the compatibility requirements of the hardware and software platforms that it needs to operate on.

## 3.7 Software System Attributes 

a) Reliability

The software should be reliable in terms of providing accurate and consistent results for all users. Factors that should be considered to establish the required reliability include testing for all use cases and scenarios, identifying and resolving all potential errors and bugs, and ensuring that the software functions correctly across different platforms and devices.

b) Availability 

The software should be available for use at all times, and any downtime should be minimized. To guarantee a defined availability level, the software should include checkpoint, recovery, and restart functionalities, as well as measures for backup and data recovery.

c) Security

The software should be protected from accidental or malicious access, use modification, destruction, or disclosure. Specific requirements to ensure security could include utilizing certain cryptographic techniques, keeping specific log or history data sets, assigning certain functions to different modules, restricting communications between some areas of the program, checking data integrity for critical variables, and assuring data privacy.

d) Maintainability

The software should be designed with maintainability in mind to ensure that it can be easily maintained and updated in the future. This may include requirements for certain modularity, interfaces, or complexity limitations to make it easy for developers to understand and update the code.]

e) Portability 

The software should be designed to be portable to other host machines and/or operating systems. The percentage of elements with host-dependent code and the percentage of code that is host dependent should be minimized. The use of a proven portable language and a particular compiler or language subset should also be considered to ensure the software can be easily ported to other platforms. Such as simple web browser in windows, apple, etc. 

## 3.8 Supporting Information 

a) The feedback and focus groups helped determine the best features needed. And was great in telling us how they reacted to the features. And the wireframes were great in showing the users/owner what can be expected and to refine out requirements.

b) We looked at other website accessibility toolbox and see what best fits and where they are lacking of accessibility. As well contacted with advocated on what is best needed. 

c) This solves what users with impairment needed to access the website of Fayrix. As well as a leading example to other website should follow.

# 4. Verification 

9.5.10 - Verification approach for input requirements:

The input requirements will be verified through reviews and walkthroughs by the development team and stakeholders.

9.5.11 - Verification approach for output requirements:

The output requirements will be verified through testing and reviews by the development team and stakeholders.

9.5.12 - Verification approach for performance requirements:

The performance requirements will be verified through load testing, stress testing, and user acceptance testing.

9.5.13 - Verification approach for interface requirements:

The interface requirements will be verified through testing and reviews by the development team and stakeholders.

9.5.14 - Verification approach for functional requirements:

The functional requirements will be verified through testing, reviews, and walkthroughs by the development team and stakeholders.

9.5.15 - Verification approach for design constraints:

The design constraints will be verified through design reviews and walkthroughs by the development team and stakeholders.

9.5.16 - Verification approach for software quality attributes:

The software quality attributes, such as reliability, availability, maintainability, and portability, will be verified through testing and reviews by the development team and stakeholders.

9.5.17 - Verification approach for environmental requirements:

The environmental requirements will be verified through testing and reviews by the development team and stakeholders.

The methods for verification will include manual testing, automated testing, code reviews, and walkthroughs. Test cases will be developed based on the requirements and acceptance criteria, and will be executed by the development team and stakeholders. Any defects found during testing will be logged and tracked until they are resolved. The development team will also conduct regular reviews and walkthroughs to ensure that the software is meeting the requirements and design constraints.

# 5. Appendices 

## 5.1 Assumptions and Dependencies 

Business needs and goals

Technological advancements and limitations

Budget and resource availability

Legal and regulatory requirements

User feedback and requirements

Organizational and cultural factors

Project timelines and deadlines

Changes in stakeholder priorities or perspectives

Market competition and demand

Environmental or physical limitations

Security and privacy concerns

Availability and accessibility of third-party software or hardware.

## 5.2 Acronyms and Abbreviations 

1. Americans with Disabilities Act (ADA): Civil rights law that prohibits discrimination against individuals with disabilities in all areas of public life. 

2. Web Content Accessibility Guidelines (WCAG): Is an internationally established set of guidelines designed to make web content more accessible to people with various impairments and devices used for browsing websites. 






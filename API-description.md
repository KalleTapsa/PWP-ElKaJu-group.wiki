# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

The 'Peculiar Places' API is for storing and managing community locations. Anyone is able to add locations and information regarding them. (name, category, description, address, postal code, city, spatial data, operating hours if applicable, user, application, trust score). Users will also be able to give reviews for the locations and share pictures relating to that location. There will be a reporting system which combined with the reviews will form a trust score that the applications using the API can use for hiding inappropriate or incorrect locations or information. User authentication will be implemented through either user accounts or device specific identifiers. This will prevent spam and allow edits by the same device/user. Each location will have an ‘application’ attribute which different applications can use to identify their own locations when querying.

The API could be used for example by a mobile application for restaurants where users can share their favourite places to eat at and review the places they've gone to.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Identify and define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

The “Peculiar Places” API allows users to find, create and interact with places. The system manages a collection of places and users. Each place includes basic information such as its name, location, geographic coordinates and a trust score. Additional details like descriptions, categories, ... can also be added when available. Every place is linked to the user who created it.
Users can write reviews, upload images and report content that can contain incorrect information or inappropriate material. A place can therefore include multiple images, reviews and reports which are submitted by different users.
Each review contains a star rating from one to five, written feedback and the time it was created. Reviews are connected to both the user who wrote them and the place they belong to. Uploaded images are linked to the user who uploaded them and a place and can include descriptions and timestamps.
Users can also report places, reviews or images. The reports are categorized based on the issue, such as incorrect information or inappropriate behavior and include information about the reporting user and the time of the report.
The system also stores review data for each place to support features such as popularity rankings and sorting.

<img width="1154" height="619" alt="diagram" src="https://github.com/user-attachments/assets/6c425369-6ebd-4744-94d3-e47556dda3ee" />
---

## API consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---
A dog park application. Users of the app could share their favourite dog parks there and share pictures of the dogpark. The users can also browse parks shared by others. 

How it uses the API. The application interacts with the API to store and retrieve park data.
When a user first creates an account, the app sends a POST to create that account.
When the user wants to delete their account they will send a DELETE to the API.
When a user wants to see all the parks nearby, the app sends a GET request to the API, which returns all the parks close to them.
When the user wants to add a park to the application they will use POST to send that location and optional description as well as other optional information of the park to the API.
When the user wants to delete their added park, they will send a DELETE to the API.
When the user wants to change the description of their added park, they will use PUT to change it.
When a user wants to see reviews of a park added by another user, they will send GET to the API to see the reviews of that park.
When the user wants to send a review of that park to the API they will send a POST with the review. 
When the user wants to change their review, they will send a PUT to the API
When the user wants to delete their review they will send a DELETE to the API.
When the user wants to add a picture to a park, they will send a POST and add that picture.
When the user wants to delete that picture they will use DELETE for that.
When the user wants to report any picture, park, or review, they will send a POST that has that report and the things id they want to report.

A service that could use our API could be for example an analytics service. 
Uses GET requests to search all the parks and the number of reviews and pictures associated with the park to calculate which parks are popular. 
Uses GET requests to search all the parks and the number of reviews and pictures associated with the park to calculate which parks are trending by depending on the timestamps of the reviews and pictures. 



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API. 

Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

Google Places API https://developers.google.com/maps/documentation/places/web-service/op-overview. Google Places API is a CRUD REST API which provides information about places such as their locations, details and photos. It also includes various ways to search for the locations using these attributes, this makes it a CRUD REST instead of pure REST. An Example client using this API is Google Maps. 

---

# Use of AI

---

We didn’t use AI for the assignment.

---


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Overview and diagram|Jussi Saariniemi|4h| 
|API consumers and related work|Kalle Tapio|4h| 
|Main concepts and relations|Elisa Tscholakov|4h| 



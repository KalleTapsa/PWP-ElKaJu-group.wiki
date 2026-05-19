# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

| Resource name          | Resource url                                               | Resource description                               | Supported Methods | Implemented |
|:----------------------:|:----------------------------------------------------------:|:-------------------------------------------------:|:----------------:|:-----------:|
| Users                  | /users/, /users/<int:user_id>/                             | User registration (API key) and user deletion      | POST, DELETE     | Yes         |
| Places                 | /places/                                                   | Collection of places, adding new place             | GET, POST        | Yes         |
| PlaceItem              | /places/<place:place>/                                     | Single place resource                              | GET, PUT, DELETE | Yes         |
| PlacesByUser           | /users/<int:user_id>/places/                               | All places created by a specific user              | GET              | Yes         |
| PlaceReviews           | /places/<int:place_id>/reviews/                            | All reviews for a place, adding a review           | GET, POST        | Yes         |
| ReviewById             | /places/<int:place_id>/reviews/<int:review_id>/            | Single review resource                             | GET, DELETE      | Yes         |
| ReviewsByUser          | /users/<int:user_id>/reviews/                              | All reviews written by a user                      | GET              | Yes         |
| ImageCollection        | /places/<int:place_id>/images/                             | All images for a place, adding an image            | GET, POST        | Yes         |
| ImageItem              | /places/<int:place_id>/images/<image:image>/               | Single image resource                              | GET, DELETE      | Yes         |
| ImagesByUser           | /users/<int:user_id>/images/                               | All images uploaded by a user                      | GET              | Yes         |
| AllPlaceReports        | /places/<int:place_id>/reports/                            | All reports for a place, adding a report           | GET, POST        | Yes         |
| ReportPlaceById        | /places/<int:place_id>/reports/<int:report_id>/            | Single place report                                | GET, PUT         | Yes         |
| ReportPlaceByUser      | /users/<int:user_id>/reports/places/                       | All place reports submitted by a user              | GET              | Yes         |
| AllReviewReports       | /places/<int:place_id>/reviews/<int:review_id>/reports/    | All reports for a review, adding a report          | GET, POST        | Yes         |
| ReportReviewById       | /places/<int:place_id>/reviews/<int:review_id>/reports/<int:report_id>/ | Single review report                  | GET, PUT         | Yes         |
| ReportReviewByUser     | /users/<int:user_id>/reports/reviews/                      | All review reports submitted by a user             | GET              | Yes         |
| AllImageReports        | /places/<int:place_id>/images/<image:image>/reports/       | All reports for an image, adding a report          | GET, POST        | Yes         |
| ReportImageById        | /places/<int:place_id>/images/<image:image>/reports/<int:report_id>/ | Single image report                     | GET, PUT         | Yes         |
| ReportImageByUser      | /users/<int:user_id>/reports/images/                       | All image reports submitted by a user              | GET              | Yes         |
---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
The main error we solved with the functional tests was our user authentication, the tests showed that it didn't work as intended and modifications were able to be made with invalid API keys. 
---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

The API meets REST principles.
Addressability: The API meets the requirements. Resources have their own stable URLs.
Uniform Interface: Meets the requirements. The API uses standard HTTP methods correctly, status codes are predictable and everything is consistent.
Statelessness: Meets the requirements, the API does not rely on stored session states, and every request contains all the necessary info needed.
Connectedness: Im not sure about the level of connectedness, if we should have navigation links in responses to improve it or not.

Pylint score for the API was 9.38/10 and for the tests 9.54/10
---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

The API uses URL converters for Places and Images, the other resources do not use URL converters.

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: 
The API uses a simple in-memory cache implemented with the global IMAGE_CACHE. It is only implemented for the get images by place (ImageCollection), because getting all images for a place is most likely a common operation and caching reduces repeated database queries and improves the response time. The cache stores a list of images for each place_id, while also using the place_id itself as the cache key.
The cache does not have a fixed expiration time, but manually removes entries to ensure that it stays up to date.
The cache entry for a place is removed whenever there is a successful upload or a succesful deletion of images to ensure that no old data is being returned.
Single images are not cashed, because the normal database operation for that is fast enough. And images by user are also not cached, because while it returns multiple images, it is most likely accessed less frequently and the caching would require an additional logic whenever a user uploads or deletes an image.

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

The API uses API keys for authentication. POST methods require an API key, this is to ensure valid owners for resources. PUT and DELETE methods require ownership, this is to ensure users can only delete or modify their own resources. GET methods do not require anything, this is since viewing the resources is public. The API keys are distributed by generating a new random key and returning it to the user in the response, the client must store this key.

---

# Use of AI

---

Models used were GPT 5.5, free version and GitHub Copilot (GPT5 mini). Prompts have not been saved. The code generated by AI was mostly skeletons and a test harness which we then refined further manually. AI was also used for debugging, as starting point for documention or when it provided convenience with menial tasks, for example "Give me the list of external libraries used in this API".

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
||Jussi Saariniemi|20h| 
||Kalle Tapio|25h| 
||Elisa Tscholakov|25h| 
|||| 



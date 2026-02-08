# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---
<img width="1570" height="784" alt="database_diagram" src="https://github.com/user-attachments/assets/f37f8bdb-b5a2-4e47-9043-8be1ded2caad" />

USERS
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|NOT NULL, greater than 0|Unique integer value for the user|Auto-increment, Unique|Primary key|

REVIEWS
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|NOT NULL, greater than 0|Unique identifier for a review|Auto-increment, Unique|Primary key|
|user_id|int|NOT NULL, greater than 0|User who wrote the review|Mandatory|Foreign key User(id)| 
|place_id|int|NOT NULL, greater than 0|Reviewed place|Mandatory|Foreign key Place(id)| 
|rating|int|NOT NULL, 0-5|Numerical rating|Mandatory, 0-5|-|
|text|varchar|-|Text review of a place|Optional|-| 
|timestamp|datetime|NOT NULL|Time of the review|Mandatory|-|
|trust_score|decimal|NOT NULL|trust score for the review|Default=4, 0-5|-| 

PLACES
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|NOT NULL, greater than 0|Unique identifier for a place|Auto-increment, Unique|Primary key|
|name|varchar|NOT NULL|Name of the place|Mandatory|-|
|description|varchar|-|Description text of the place|Optional|-|
|category|varchar|Predefined categories|Category of the place (e.g. Restaurant)|Optional|-|
|address|varchar|NOT NULL|Address of the place|Mandatory|-|
|postal_code|varchar|NOT NULL|Postal code of the place|Mandatory|-|
|city|varchar|NOT NULL|City name of the place|Mandatory|-|
|latitude|decimal|NOT NULL|Geographic latitude of the place|Mandatory|-|
|longitude|decimal|NOT NULL|Geogrpahic longitude of the place|Mandatory|-|
|user_id|int|NOT NULL|User who created the place entry|Mandatory|Foreign key User(id)|
|application|varchar|NOT NULL|application where the entry belongs to|Mandatory|-|
|trust_score|decimal|NOT NULL|trustworthiness of the entry|Default=4, 0-5|-|

IMAGES
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|NOT NULL|Unique identifier for a images|Auto-increment, Unique|Primary key|
|user_id|int|NOT NULL|User who wrote the review|Mandatory|Foreign key User(id)|
|place_id|int|NOT NULL|Reviewed place|Mandatory|Foreign key Place(id)| 
|image_path|varchar|NOT NULL|Path to the folder where image is stored|Mandatory|-| 
|description|varchar|-|Description of the image|Optional|-|
|timestamp|datetime|NOT NULL|Time of when image was posted|Mandatory|-|
|trust_score|decimal|NOT NULL|trust score for the image|Default=4, 0-5|-| 

REPORTS_PLACE
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|NOT NULL, greater than 0|Unique identifier for a report of a place|Auto-increment, Unique|Primary key|
|user_id|int|NOT NULL|Id of the user who is reporting|Mandatory|Foreign key User(id)|
|place_id|int|NOT NULL|Id of the reported place|Mandatory|Foreign key Place(id)|
|report_type|enum|NOT NULL|type of the report|Mandatory, Enum: inappropriate, incorrect, accurate|-|
|timestamp|datetime|NOT NULL|Time of report|Mandatory|-|

REPORTS_REVIEWS
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|NOT NULL|Unique identifier for a report|Auto-increment, Unique|Primary key| 
|user_id|int|NOT NULL|User who wrote the review|Mandatory|Foreign key User(id)|
|review_id|int|NOT NULL|id the review|Mandatory|Foreign key Review(id)| 
|report_type|enum|NOT NULL|type of the report|Mandatory, Enum: inappropriate, incorrect, accurate|-|
|timestamp|datetime|NOT NULL|Time of report|Mandatory|-|

REPORTS_IMAGE
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|NOT NULL, greater than 0|Unique identifier for a report of an image|Auto-increment, Unique|Primary key|
|user_id|int|NOT NULL|Id of the user who is reporting|Mandatory|Foreign key User(id)|
|image_id|int|NOT NULL|Id of the reported image|Mandatory|Foreign key Image(id)|
|report_type|enum|NOT NULL|type of the report|Mandatory, Enum: inappropriate, incorrect, accurate|-|
|timestamp|datetime|NOT NULL|Time of report|Mandatory|-|

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

# Use of AI

---

Copilot was used to generate generic access functions which were then manually refined for our purposes.

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
||Jussi Saariniemi|6h| 
||Kalle Tapio|6h| 
||Elisa Tscholakov|6h| 

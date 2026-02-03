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
USER
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|user_id|int|NOT NULL, greater than 0|Unique integer value for the user|Auto-increment, Unique|Primary key|

REVIEW
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|NOT NULL, greater than 0|Unique identifier for a review|Auto-increment, Unique|Primary key|
|user_id|int|NOT NULL, greater than 0|User who wrote the review|Mandatory|Foreign key User(id)| 
|place_id|int|NOT NULL, greater than 0|Reviewed place|Mandatory|Foreign key Place(id)| 
|rating|int|NOT NULL, 0-5|Numerical rating|Mandatory, 0-5|-|
|review|varchar|-|Text review of a place|Optional|-| 
|timestamp|datetime|NOT NULL|Time of the review|Mandatory|-|
|trust_score|decimal|NOT NULL|trust score for the review|Default=4, 0-5|-| 

PLACES
|Name | Type|Restrictions|Description|Characteristics | Relations|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|Values greater than 0|Identifier for the place|Unique primary key |Primary Key|
|place_name|varchar|Not null|Name of the place|-| -|-|
|description|varchar|-|Description text of the place|Nullable|-|
|category|varchar|Given categories|Category of the place (e.g. Restaurant)|-|-|
|address|varchar|Not null|Address of the place|-|-|
|postal_code|varchar|Valid format for postal codes|Postal code of the place|-|-|
|city|varchar|Not null|City name of the place|-|-|
|latitude|decimal|Valid latitude format|Geographic latitude of the place|-|-|
|longitude|decimal|Valid longitude format|Geogrpahic longitude of the place|-|-|
|user_id|int|Must exist in user_id|Creator of the place entry|foreign key|To user|
|application|varchar|-|application where the entry belongs to|-|-|
|trust_score|decimal|0-5|trustworthiness of the entry|default value:4|-|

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

REPORT PLACE
|Name | Type|Restrictions|Description|Characteristics | Relations|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|Values greater than 0|Identifier for the report of the place|Unique primary key |-|
|user_id|int|Must exist in user_id|Id of the user who is reporting|Foreign key|To user|
|place_id|int|Must exist in place_id|Id of the reported place|Foreign Key|To place|
|report_type|enum|Valid format|Either incorrect or inappropriate report|-|-|
|timestamp|datetime|Valid date and time|Time of the report|Default:current time|-|

REPORT REVIEWS
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|NOT NULL|Unique identifier for a report|Auto-increment, Unique|Primary key| 
|user_id|int|NOT NULL|User who wrote the review|Mandatory|Foreign key User(id)|
|review_id|int|NOT NULL|id the review|Mandatory|Foreign key Review(id)| 
|report_type|enum|NOT NULL|type of the report|Mandatory, Enum: inappropriate, incorrect, accurate|-|
|timestamp|datetime|NOT NULL|Time of report|Mandatory|-|

REPORT IMAGE
|Name | Type|Restrictions|Description|Characteristics | Relations|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|Values greater than 0|Identifier for the report of the image|Unique primary key |-|
|user_id|int|Must exist in user_id|Id of the user who is reporting|Foreign key|To user|
|image_id|int|Must exist in image_id|Id of the reported image|Foreign Key|To image|
|report_type|enum|Valid format|Either incorrect or inappropriate report|-|-|
|timestamp|datetime|Valid date and time|Time of the report|Default:current time|-|

:pencil2: *Do not forget to include a diagram presenting the relations*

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

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 
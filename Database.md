![alt](url)# Important information for Deadline 2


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

**Users:**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Id|Int|Positive integer|Identifier of user|Primary key, Auto increment|Events.Organizers, Seats.ReserveFor|
|Username|String|64 chars|Username of user|Unique| None|
|FirstName|String|64 chars|First name or user|None| None|
|LastName|String|64 chars|Last name of user|None| None|
|Email|String|64 chars|Email address of user|Unique| None|
|Phone|String|64 chars|Phone number of user|None| None|
|IsAdmin|Boolean|True/False|Global admin status|None| None|
|DOB|Date|Valid date|Date of birth of user|None| None|
|CreatedAt|Date|Valid date|Date of account creation|None| None|
|LastLogin|Date|Valid date|Date of last login|None| None|

**Events:**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Id|Int|Positive integer|Identifier of event|Primary key, Auto increment|None|
|Name|String|64 chars|Name of event|unique|None|
|Desc|String|256 chars| Description of event|None|None|
|Organizers|Users.Id|Valid user| Main organizer of event|None|Users.Id|
|Location|Locations.Id|Valid location| Location of event|None|Locations.Id|
|Date|Date|Valid date|Date of event|None| None|

**Organizers:**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|EventId|Events.Id|Valid event identifier|Event for organizers|Primary key|Events.Id|
|UserId|Users.id|Valid user identifier|Organizers of the event|Primary key|Users.Id|

**Locations:**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Id|Int|Positive integer|Identifier of location|Primary key, Auto increment| Events.Locations, Seats.Location|
|Name|String|64 chars|Name of event|unique|None|
|Desc|String|256 chars| Description of event|None|None|
|SeatsNum|Int|Positive integer|Number of seats in location|None|None|

**Attendees:**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Id|Int|Positive integer|Identifier of event|Primary key, Auto increment|None|
|EventId|Events.Id|Valid event identifier|Event for attendees|None|Events.Id|
|UserId|Users.id|Valid user identifier|Attendees for event in users|None|Users.id|

**Seats:**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Id|Int|Positive integer|Identifier of seat|Primary key, Auto increment|None|
|Location|Locations.Id|Valid location| Location of seat|None|Locations.Id|
|Type|String|64 chars|Type of seat|None|None|
|ReservedFor|Attendees.id|Valid user|Seat reservation|Nullable|Attendees.id|
|Num|Int|Positive integer|Seat number|None|None|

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
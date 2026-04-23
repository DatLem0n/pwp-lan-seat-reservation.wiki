![alt](url)# Important information for Deadline 2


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
|Id|Long|Positive integer|Identifier of user|Primary key, Auto increment|EventOrganizers.UserId, Seats.ReservedForUserId|
|Username|String|64 chars, not null|Username of user|Unique|None|
|Password|String|64 chars, not null|Hash of user password|None|None|
|FirstName|String|64 chars|First name of user|Nullable|None|
|LastName|String|64 chars|Last name of user|Nullable|None|
|Email|String|64 chars, not null|Email address of user|Unique|None|
|Phone|String|64 chars|Phone number of user|Nullable|None|
|IsAdmin|Boolean|True/False, not null|Global admin status|Default false unless set|None|
|Dob|Date|Valid date|Date of birth of user|Nullable|None|
|CreationDate|Date|Valid date|Date of account creation|Nullable|None|
|LastLogin|Timestamp|Valid date|Date of last login|Nullable|None|

**Events:**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Id|Long|Positive integer|Identifier of event|Primary key, Auto increment|Locations.EventId, EventOrganizers.EventId|
|Name|String|64 chars, not null|Name of event|None|None|
|Description|String|256 chars|Description of event|Nullable|None|
|Date|Date|Valid date|Date of event|Nullable|None|

**EventOrganizers:**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Id|Long|Positive integer|Identifier of organizer mapping|Primary key, Auto generated|None|
|EventId|Events.Id|Valid event identifier|Event reference|None|Events.Id|
|UserId|Users.Id|Valid user identifier|Organizer reference|None|Users.Id|
|EventId + UserId|Composite|Must be unique pair|Prevents duplicate organizer assignment|Unique constraint|None|

**Locations:**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Id|Long|Positive integer|Identifier of location|Primary key, Auto increment|Seats.LocationId|
|Name|String|64 chars, not null|Name of location|Unique(EventId, Name)|None|
|EventId|Events.Id|Valid event identifier, not null|Event for location|Foreign key|Events.Id|

**Seats:**
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Id|Long|Positive integer|Identifier of seat|Primary key, Auto increment|None|
|Version|Long|System managed|Optimistic locking version|Used by JPA `@Version`|None|
|LocationId|Locations.Id|Valid location, not null|Location of seat|Foreign key|Locations.Id|
|Type|String|64 chars|Type of seat|Nullable|None|
|ReservedForUserId|Users.Id|Valid user|Seat reservation target|Nullable|Users.Id|
|SeatNumber|Integer|Positive integer, not null|Seat number in location|Unique(LocationId, SeatNumber)|None|

---

<img width="1470" height="784" alt="image" src="https://github.com/user-attachments/assets/53b5f76d-70e6-476b-8ff7-8bb71dc009ff" />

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
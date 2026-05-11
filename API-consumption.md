# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
The client application is a lightweight browser UI for LAN event seat booking and administration. Its goal is to give end users a simple way to register/login, browse events and locations, view seat availability, and create/cancel reservations without using a separate REST client tool. The client consumes the project REST API for authentication, event/location/seat listing, reservation operations, user profile administration, and organizer-side management actions (create/delete event, location, and seat batches).

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---


```mermaid
flowchart TD
    User[User] --> UC1[Login or register]
    User --> UC2[Browse events and locations]
    User --> UC3[View seat map]
    User --> UC4[Reserve seat]
    User --> UC5[Cancel reservation]
    User --> UC10[Read reservation details]
    Admin[Admin] --> UC11[Manage users]
    Organizer[Organizer/Admin] --> UC6[Create event]
    Organizer --> UC7[Create location]
    Organizer --> UC8[Create seats]
    Organizer --> UC9[Delete event/location/seat]

    UC1 --> A1["POST /auth/register, POST /auth/login"]
    UC2 --> A2["GET /events, GET /events/{eventId}/locations"]
    UC3 --> A3["GET /events/{eventId}/locations/{locationId}/seats"]
    UC4 --> A4["POST /events/{eventId}/locations/{locationId}/seats/{seatId}/reservation"]
    UC5 --> A5["DELETE /events/{eventId}/locations/{locationId}/seats/{seatId}/reservation"]
    UC6 --> A6["POST /events"]
    UC7 --> A7["POST /events/{eventId}/locations"]
    UC8 --> A8["POST /events/{eventId}/locations/{locationId}/seats"]
    UC9 --> A9["DELETE /events/{eventId}, DELETE /events/{eventId}/locations/{locationId}, DELETE /events/{eventId}/locations/{locationId}/seats (body: id)"]
    UC10 --> A10["GET /events/{eventId}/locations/{locationId}/seats/{seatId}/reservation, GET /events/{eventId}/locations/{locationId}/seats/reservations"]
    UC11 --> A11["GET /users, GET /users/{userId}, PUT /users/{userId}, DELETE /users/{userId}"]
```

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://zapier.com/blog/best-wireframe-tools/">https://zapier.com/blog/best-wireframe-tools/</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

```mermaid
flowchart TD
    Home[index.html]
    Auth[auth.html]
    Seats[seats.html]
    Manage[manage.html]
    LoggedOut[logged-out.html]

    Home --> Auth
    Home --> Seats
    Home --> Manage
    Auth --> Seats
    Seats --> Auth
    Seats --> Manage
    Manage --> Seats
    Manage --> Auth
    Auth --> LoggedOut
```

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (show the possible screens that you can access from one specific screen, that is a hierarchy of screens)

</bloquote>

</details>

---

```mermaid
flowchart LR
    A[Open site] --> B{Token in localStorage?}
    B -- No --> C[auth.html]
    B -- Yes --> D[seats.html]
    C --> E[POST /auth/login]
    E --> D
    D --> F[Load events + locations + seats]
    F --> G[Reserve or cancel seat]
    D --> H[manage.html]
    H --> I[Create/delete event, location, seats]
    D --> J[Logout]
    H --> J
    J --> K[logged-out.html]
```

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

Client implementation is in the `client/` directory. It is served by Nginx in the Docker setup and uses fetch calls to the API base URL (`/api`). Key implemented features are:

- JWT login/register flow and token storage in browser localStorage.
- Protected screens for seat reservation and event management.
- Event/location selectors and live seat rendering with reservation dialog actions.
- Reservation reporting views for one seat or all seats in a location.
- User-management screen for listing, reading, editing and deleting users.
- Organizer controls for creating and deleting events/locations/seats.


screenshots:

Home page when logged out:
<img width="953" height="312" alt="image" src="https://github.com/user-attachments/assets/0ec7e729-88a6-487f-8194-13f4eecf0d3a" />


Home page when logged in:
<img width="969" height="314" alt="image" src="https://github.com/user-attachments/assets/099a7515-c481-4642-afe1-0bbf57a0f953" />


Registration:
<img width="964" height="816" alt="image" src="https://github.com/user-attachments/assets/2508206f-aa7a-4753-8f85-062e9aa67e4a" />

Event management:
<img width="1019" height="986" alt="image" src="https://github.com/user-attachments/assets/551e20ba-cbd2-4ba0-bc32-7cd3c3425968" />

Seat reservation:
<img width="973" height="615" alt="image" src="https://github.com/user-attachments/assets/a9165489-4e56-41bc-9563-a0b1ac351fac" />

User management:
<img width="1003" height="737" alt="image" src="https://github.com/user-attachments/assets/e3955d5c-b9ce-461a-9cf6-5ff80eb92cdd" />


---


# Auxiliary Service

## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

A Telegram bot that can be used to query event details from the backend. The bot uses the same API as the frontend client. It would be possible to query the data straight from the database. This would be useful in high load applications where extra load on the API service would have a negative effect on query performance.

<img width="554" height="621" alt="image" src="https://github.com/user-attachments/assets/16ab0c66-6033-492d-96ed-417ff86683ea" />
<img width="554" height="621" alt="image" src="https://github.com/user-attachments/assets/4de34399-9bc9-47e2-ad52-23cea8005dc6" />


### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

```mermaid
flowchart LR
    Client[Browser client] <--> API[Spring REST API]
    API <--> DB[(MariaDB)]
    Aux[Auxiliary service] <--> API
```

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---


# Use of AI

---

Cursor AI was used to improve wording and help with mermaid graph formatting in the documentation. Everything was verified manually against the implementation. Agentic AI was used to help with developing the client.

---

# Resources allocation for whole project
| **Student**|**Estimated time**|
|:----------:|:----------------:|
|Kalle Asmundi|130h| 
|Eemeli Kyröläinen|125h| 
|Ville Kujala| 105h|
 
 
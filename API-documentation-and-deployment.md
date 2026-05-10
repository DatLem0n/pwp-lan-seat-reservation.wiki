# Important information for Deadline 4


---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>are going to make the API available for others to use. To that end, they are going to write documentation and deploy the API in a network infrastucture to make it available for others to sue</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Write API documentation</li>
<li>Deploy an API in an infrastucture (either Docker or server)</li>
</ul>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 19 points)</strong>
</summary>

<bloquote>
You can get a maximum of 19 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---

API Docs link:
https://pwp.kuusinet.fi/apidocs/


---

# Web API deployment

**NOTE: This section might have some changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</bloquote>

</details>

---

<img width="766" height="931" alt="deployment_diagram" src="https://github.com/user-attachments/assets/8d9ec5ec-22b3-49ea-9bf4-281b31f15abf" />


---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---

:pencil2: *Add your text here*

**Database: MariaDB**  
Database serves as the "Source of Truth" and manages structured data such as user information and event details. A relational database is critical for this system to ensure data integrity and concurrency control, making sure that two users cannot reserve same seat at the same time. Also it keeps track of relations between different entities: events <-> locations <-> seats <-> users.  
Possible alternatives for database: PostgreSQL, MySQL or SQLite.

**Backend framework: Spring Boot**  
Spring Boot is the framework with which the API is built. Spring provides implementations of REST endpoints, which can be easily tailored. Spring addon JPA make interfacing with the database painless. JPA the reduces risk of programmer error by abstracting the database operations into simple to use interfaces. Spring reduces the amount of boilerplate code needed to create a functional web app. We chose Spring Boot for it's robustness and for the Java development experience.  
Possible alternatives: Flask, FastAPI

**Containerization platform: Docker**  
Docker together with Docker Compose is used to create and run all the pieces of the application. Docker makes the application portable and makes development easy. Docker Compose streamlines the deployment process into a single file and command.  
Possible alternatives: Kubernetes, LXC, bare metal

**Web server and reverse proxy: Nginx**  
Nginx both serves the frontend files to for the client and proxies requests to the API. Nginx handles TLS termination for all the endpoints.  
Possible alternative: Apache

**Certificate manager: Certbot**  
Certbot manages the certificate needed for TLS. Certbot gets the certificate from Lets Encrypt. It also periodically checks if the certificate needs to be renewed, if it does, Certbot renews it.  
Possible alternative: Manually managing certificates

**API documentation: Swagger**  
Swagger serves the API documentation on an interactive and easy to read webpage.

 
---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or created by AI.</strong>
</bloquote>

</details>

---

:pencil: *Do not need to write anything here. Deploy your API and include all necessary files in the repository*

---

# Use of AI

---

Cursor AI was used to assist with the creation of the OpenAPI documentation. Base document was created by hand and then the formatting and strings were matched with the help of the cursor AI agent. Everything was then checked manually against the implementation.

---

# Resources allocation
See DL5 for whole project

# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name
---



Eemeli Kyröläinen

---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

For future improvements I would like to include *Event Organizers* column that is already in database (currently unused) for creation/deletion of events/locations/seats in similar way to already existing admin privileges in the current version but only for creating events (including locations and seats) or deleting their own events. This would need addition of some kind of applying endpoint for normal users to be promoted as a event organizer. I would also like to have some way of creating admin users without having manually set admin permissions from database. All of this would also need more tests for different scenarios that might occur. Lastly the client is also quite crud in it's current form and would need some visual upgrades but all in all current state of the project covers basic needs of a seat reservation API.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

If I were to do this project again from the start, I would firstly design all the different endpoints and how they would look and work, after that I would design business logic and database for the endpoints. Because we designed in directly opposite way, the endpoints feel a bit clunk in the way they are implemented based on database design. This endpoint first design style would also allow frontend development to be started way earlier as we would know how the endpoints should look and act.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

Most of the difficulties came from learning how Spring Boot works and how to develop different parts of the API and business logic with it. This was not made any easier with Java way of generating a lot boilerplate code at runtime with annotations. But personally for me the most difficult parts were debugging different errors that arise as the project grew to multiple components and dozens of source files inside the Java part of the code base alone. This made it difficult to determine what caused which error as you needed to hop through multiple files and make sure that components are connected correctly. I think the easiest part was the actual writing the code once I got hang of how different parts of the project should work.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

I think the course has a little too much work as most of the people who take this course don't have much if any previous experience in creating APIs, so most of the stuff in this course is new knowledge and needs to be understood before it can be used. So I think the project scope should be reduced by removing the Auxiliary Service or the Client part as the backend and database design take already a lot of time. Also there should be more times in Lovelace for meetings and other reservations as we were forced to take middle point meeting with end meeting as there as were no times available at the first deadline meetings the were suitable for our all of our schedule.

---

# Use of AI

**AI is forbidden in this section**

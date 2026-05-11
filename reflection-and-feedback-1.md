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



Kalle Asmundi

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



The main improvement I would do is have the reservations in their own table instead of just being an attribute of the seat. The current implementation works just fine, but a separate reservation object would allow for more detailed information and complex handling. I would also explore making the locations independent of events. The relations works well for LAN parties, but if I wanted the API to be more general separating locations and events could be useful. In addition there are a few features needed to make the API production ready like event organizer permissions for event management etc.. 

The client is quite basic currently and the UX is not that great. That would need some improvements as well. For example normal users can see pages they probably should not. No sensitive information is shown but the page is still accessible. A separate admin section for the site would resolve this problem. There is also no way of "promoting" a user to admin through the API. Right now that has to be done straight on the database. All in all the application stack, in it's current state, could be used for seat reservation at a real LAN party.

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


The main thing I would do differently is the reservation storing in the database in the way explained above and perhaps separating the locations and events. I would also take time to carefully design the endpoints and design them in a way that perhaps does not reflect how the database is laid out. The endpoints should be designed first before starting to think about the database or other logic. This would likely lead to a simpler and more cohesive API and also help with client development. I would also delegate the frontend development to someone who knows and enjoys that.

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

Nothing especially difficult stands out, but understanding the Spring Boot way of doing things took some time. Since Java is such a verbose language the amount of files started to grow rapidly as the project went forward. This made it quite difficult to keep track of where everything was. Spring Boots level of abstraction was both a blessing and a curse in that sense that it hid some of the verbose Java code, which lead to some confusion about how things were working. Getting the certificates in a predictable way also took some effort. Making the Telegram bot had it's own learning curve too. Easiest part was the deployment since that is what I know the best. This project also made me realize that I do not like doing frontend development.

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

The course addresses and interesting and important topic and provides a platform for creating an actually useful application. It does seem though that there might have been some scope creep in the requirements of the course, perhaps due to AI. This course needs a lot of hours put into it. Perhaps some parts like the auxiliary service could be omitted in favor of more focus on the API. The documentation required, while also necessary, is quite extensive and takes away from development time. The exercises in Lovelace gave good insights into API design and development. They also made me realize that choosing to build our API with Spring Boot was the right decision. In conclusion quite a fun but taxing course, that we got a project out of that might used for real one day.

---

# Use of AI

**AI is forbidden in this section**


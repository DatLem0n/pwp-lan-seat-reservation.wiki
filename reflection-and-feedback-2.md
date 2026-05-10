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



Ville Kujala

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



For our use case the API currently works fine, but if it were to be used in another project, I would like to make reservations entirely their own endpoint. This would allow for them to be handled independently of all the events and locations and decouple the reservation from the event. I would also like for the locations to exist independently of the events, in which case location templates could be created and events could directly use those with minor modifications. 

As for the client, the UI/UX is currently very debugging focused and is meant to perform all the operations that the API supports. It is not meant to go to an end user yet. It is implemented in a way that it could *in theory* used, but is not intuitive at all. The current client also has no clear way for the end-user to modify their own account information, as the client offers the "admin panel", but doesn't currently have a separate tab for the user themselves. The user can modify their profile by manually decoding their JWT and fetching the userID from there, and inputting that into the client.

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


If we were to start the project again now, I think we should focus more on what the public facing side of API would look like, and what the purpose of that would be, instead of focusing on creating just the back-end for our specific need. We started the project by basically directly working on the database design, and then built the API directly on top of that. This made the public facing side very closely match the inner workings of the backend and created a very verbose interface. We then got some useful feedback from our mid-term meeting and pivoted the API side to better match the desired outcome.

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

I think the most difficult part about working with this project was understanding how spring boot works. Java is by its nature a very verbose language, and spring boot creates a very high level abstraction on top of all that, which felt very confusing in the beginnning. Also having worked largely in C for the past year as part of my work, I've also had to re-learn a lot of Java quirks.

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

The course itself is good, but the workload is pretty intense for a 5 ECTS course. You could consider upping the course credits to 8 ECTS, or decreasing the workload by either removing the need for all the testing and api consumption (not a perfect solution, I know). The course documentation also took a lot of time, which could have been spent on developing the project further. I liked the exercises in Lovelace, and feel that those taught me a lot on the basics of API design, so those should definitely be kept in the course. Mostly I feel that the course project has had some scope creep, potentially due to allowing the use of AI.

Personally I do not like that AI is allowed in course projects, as I feel like it diminishes the value of learning and encourages quick and easy solutions. I understand that this is a complicated subject, but in my opinion if you are in university you should be responsible for your own studying.

Keeping the project size manageable might allow for people to "cheat" and get the easy grade, but it would also allow people like me to actually be able to complete the course with a good grade the old fashioned way, in a timely manner. I feel that there will be a rude awakening for those who shortcut their way through all courses with AI, when they actually need to find a job in the industry.

---

# Use of AI

**AI is forbidden in this section**

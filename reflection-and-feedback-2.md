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



Jussi Saariniemi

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

We pretty much managed to include all the functionalities with the API that we wanted, and I am happy with the result. The only obvious glaring problem with the API is the SQLite database, and we should definitely move to a better database solution that can actually handle a lot of simultaneous reads and writes. Few other additions that I would like to make are being able to respond to peoples reviews, system that assigns people identifiers in the confines of that places review sections to allow for better discussion. Testing and tweaking with the Trust score system to actually make it a reliable form of moderation, because I suspect the current implementation would not hold up as an reliable form of moderation in actual use. Also extending the Trust score system to users to further improve it (Spam reporters reports valuing less than trusted individuals etc.) 

The client on the other hand is very barebones in terms of the functionalities of the API that it uses. For example, we completely forwent implementing the reporting system, and editing and deleting of reviews and pictures. Client would also really benefit from keeping track of the users location so the user could see where they are in the map, this could then allow for the client to for example suggest the user highest rated rocks closest to them etc.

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

Better organize who does what so members could work better individually and still be coordinated. 4th group member would also have been good. Do things on time, and not procrastinate it so much. That gave us a lot of unnecessary problems, when you delay doing something due to not knowing what and how. Also I would like to have implemented a client meant for machines instead of humans, and taken machine clients more into consideration when designing that building the API. Since I feel like we were only thinking of human used clients when designing the API. Thats about it, this the second time Im taking the course so "most of the things that I would do differently if I were to do the project again" I did do this year. (Last year two of my group members dropped the course so kinda lost motivation) Main one of these being having a better and more interesting idea for an API, and properly planning it.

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

Coordination with group members and size of the project combined with the length of the course, like the course started almost 6 months ago. So it is hard for me to even remember the problems we were having at the start of the project. One of the hardest parts of the project is coming up with a good, interesting, and workable idea for the API, especially if you have never build any kind of API or even had much direct interactions with one. Obviously the client was another hard part since there wasn't much instructions on how to make one. Easy part was the deployment and documentation deadline, since there was good instructions for both and you weren't really creating anything new, just documenting and deploying. 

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

The course was challenging, one of the hardest ones in recent memory, and I feel that I've learned a lot. I feel that courses like this where you need to actually create something, like an API, are the ones where you learn the most. My problems with the course lie in the fact that little too much of those challenges had to do with the logistics of the course rather than the learning part. For example, the exercises that required you to deploy something to the university cloud, or interacting with the university servers, caused me a lot of headache with the having to reserve a floating IP just to do the exact same thing I've already done locally, to the exercise checker not working due to some university network error, while I have my vm running in the limited cloud resources. Just seems like a lot of unnecessary complexity and points of failure for completing the exercises which are not even the main point of the course. So I would prefer if the exercises were just completely local work, and then the cloud would be reserved for the important part of the course, which is deploying the project.

To my next point I already got clarification in the final meeting, but I will still address it. The client and auxiliary service part seemed a little disconnected from the rest of the course, and there wasn't any instructions on how to make a human usable client. But Mika clarified in the meeting that the course is moving towards having the client be for machines, and not a GUI human usable client, which makes a lot more sense for the course.

---

# Use of AI

**AI is forbidden in this section**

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



Kalle Tapio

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
Couple of things I would do to improve the API would be making some kind of pagination for get places, reviews, images, and reports. Currently there is none, but for example for the get places we could add pagination depending on the location where the user is and it would fetch only places that are in a certain radius from him. Also if there was for example a lot of reviews for a place there should be pagination for that also since we should not load million reviews at once. Then also the users, places etc. should have a public id that is an UUID or something similar that is shown and used in the URLs so the integer primary key never leaves the server. Also, in the current version of the API there is no rate limiting for any calls, so that could be done to prevent brute force on login or abusing other end points. Hypermedia could also be added to calls so clients would not have to hardcode urls. 

The client could be improved by adding more error states to textfields so users would know better what they are doing wrong when trying to add wrong kind of information. Also the client now stores the users authentication token to localStorage and they can't delete their user at all. Instead of using localStorage we could use HttpOnly Cookies which are a bit more secure. We currently also have no pagination on the client because the API doesn't have that either so adding that to the client would also make it more user friendly when fetching a lot of places, reviews, etc. 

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
The API has a lot of resources and calls we didn't end up using for the client so I think I would not implement those and focus on making some security measures and other things I talked about above. I also felt like the client could have been better if we started earlier with it, so I would have started implementing that when we were already doing the API itself to know which things we actually need. 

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

Main difficulties were with the client since none of us had any previous experience on creating UI clients on the web. Learning React so quickly was a bit frustrating, but we managed to do something at least. The client ended up being better than I though at least, since there are so many React tutorials on the internet and AI helped with that also when encountering mysterious problems. There were for example some re-rendering problems after sending images and without tutorials and AI I would not had figured out what was the reason for that.

Also, the API implementation took us a lot longer than I thought it would. There was just so many things to consider and I felt like we didn't see eye to eye on some stuff so it slowed us down a bit. For example we implemented reports for places, review, and images, but in my opinion we could have left it only for images and places.

After handling the API implementation the documentation and deployment part was quite easy. The instructions on exercise 3 for deployment were very good so we could follow those almost the same for our project also. Of course it was a bit tiring implementing and reviewing the API documentation part, but after it was done I finally felt like we are actually creating something useful and that with a bit of work could be actually used.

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
As we already stated in the live presentation of our project it felt like the client requirements felt disconnected from the rest of the course. The course was about API design and implementation rather than frontend development. Building the React UI from no previous experience just felt too steep of a step and because we were tangled on that we decided to not even try to do the auxiliary service. I think there could have been more attention also for endpoint protection like rate limiting and non-sequential identifiers. 

I think what should be changed is to lose the client implementation part from the project completely or just improve it up to date with the exercises. The project is quite time consuming already to the deployment part and because this course is about the API implementation I think the client part should not be as big as it is right now. 

What I would not change is the current exercises. They are very thoughtfully implemented and I learned a lot from them. I would just add something more about the security measures.

---

# Use of AI

**AI is forbidden in this section**


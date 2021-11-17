# Requirements and Specification

## WoonDongJang (운동장)

 Members

- Eunman Park <2016-19762> silverman.unicom@gmail.com
- Juyoung Bae <2017-16030> godante27@gmail.com
- Kyungwon Lee <2017-18273> kw375310@gmail.com
- Seungryeol Baik <2014-10766> sunnybaik100@gmail.com

# Project Abstract

---

WoonDongJang is a service that helps people find neighbors to exercise with near their homes. A lot of people are looking for someone to exercise with. And they usually prefer to exercise close to home without going far. That is why WoonDongJang focuses on two keywords, exercise and neighborhood.

A user should verify his/her location after signup. The verified user can freely use the service. The user can be either a host or a guest. A host writes a post to gather guests and share a link of a KakaoTalk Open Chat. A guest searches for a post and join it.

# Document Revision History

---

<aside>
📍 Rev. 1.0 2021-10-16  -  initial version
Rev. 1.1 2021-10-29  -  add ML feature description and update User Interface
Rev. 1.2 2021-11-11  -  edit ML feature description and update User Interface & other minor fix in user profile and post detail page.

</aside>

# Customer

---

Anyone looking for neighbors to play a sport or exercise with can be our customer. From light jogging to team sports like soccer, any type of exercise is possible. Customers can find verified neighbors in WoonDongJang and make appointments to exercise together.

# Competitive Landscape

---

### Competitors

- [Daangn Market (Karrot)](https://www.daangn.com/)
- [Naver Cafe Ewoot](https://m.cafe.naver.com/ca-fe/home/town/talks)
- [Munto](https://www.munto.kr/)

### Competitor Analysis

Daangn Market and Naver Cafe Ewoot are neigborhood-based services. They provide platforms to trade secondhand goods, share local news and exchange recommendations. On the other hand, Munto is interest-based, not neighborhood-based. It helps people with similar interests gather and engage in social activities.

Unlike the above three competitors, WoonDongJang is specialized in exercise and sports. It targets people who are interested in exercising or playing sports, and connects neighbors so they can have fun together. In other words, WoonDongJang is neighborhood-based and interest-based at the same time.

# User Stories

---

## 1.  Profile Settings [All Users]

---

### Actors

---

Users who just signed up.

### Precondition

---

The user must have finished signing up.

### Trigger

---

User finishes signing up and lands on the "Profile Setting" page.

### Scenario

---

### Profile Settings**: Success**

1. User lands on the "Profile Settings" page upon signing up.
2. User clicks on the "Verify Location" button.
3. The "My Location" field such as gu, dong is auto-filled in after verification.
4. User fills out the "Introduction" field.
5. From the drop down menu, user selects "gender" among 2 options of "MALE" and"FEMALE".
6. User selects an exercise type from a drop down list of "Preferred Exercise".
7. After adding an exercise, user selects his/her skill level in that exercise on a scale of 1 to 3.
8. User repeats steps 6 and 7 with no limit on the number.
9. User clicks the "Submit" button.
10. On clicking "Submit", the user is redirected to the "Main" page.

**Exceptions:**

1. User does not verify his/her location.
2. User does not fill in the "Introduction" field.
3. User does not select any exercise type from the "Preferred Exercise" field.

**Acceptance Tests:**

1. Given the user has clicked the "Verify Location" button, the "My neighborhood" field should be auto-filled in.
2. Given the user selected an exercise type from the "Preferred Exercise" list, corresponding "Skill Level" field must show up.
3. Given the user verified location, filled in introduction and selected at least one type of exercise, upon clicking the "Submit" button the user is directed to the "Main" page.

## 2.  Create a New Post [Host]

---

### Actors

---

User who wants to gather people to exercise with

### Precondition

---

The user has to be a registered user and be logged in.

### Trigger

---

User goes to the "New Post" page.

### Scenario

---

### Create**:Success**

1. Host user is on the "New Post" page.
2. Host user selects an **exercise type.**
3. Host user fills out the **title** of the post.
4. Host user fills out the **description** of the post.
5. Using the map API, host user sets up a **place** to meet.
6. Host user sets the **minimum number** of people required for opening a Kakaotalk Open Chat for participants.
7. Host user sets the **maximum number** of people that can join.
8. Host user sets the **date and time** to meet.
9. Host user enters **the open chat kakaotalk link** they created for their appointments.
10. On clicking "**Create**", host user moves to the "Post Detail" page that is created.

**Exceptions:**

1. Host user does not select any "exercise type".
2. Host user does not fill out "title" field.
3. Host user fills out the description of the post.
4. Host user does not set a "place" to meet.
5. Host user does not fill out "minimum number of people to be recruited" field.
6. Host user does not fill out "maximum number of people to be recruited" field.
7. Host user does not set the "date and time".
8. Host user does not set the "open chat kakaotalk link" field.
9. If the entered open chat kakaotalk link is not a valid kakaotalk link.

**Acceptance Tests:**

1. Given the host user selects "basketball" as the exercise type.
2. Given the host user fills out title field as "Looking for the people to play 3:3 basketball in Seocho Middle School"
3. Given the host user fills out additional description for their post as "I'm looking for people to play basketball with on the weekend~"
4. Given the host user sets the place as "Seocho Middle School" on the map, the selected location should be enlarged.
5. Given the host user fills out 6(host included) as minimum number of people to be recruited.
6. Given the host user fills out 10(host included) as maximum number of people to be recruited.
7. Given the host user sets "Sunday October 17th 5pm - 7pm" as the appointment time.
8. Given the host user sets "open.kakaotalk.com" as the open chat kakaotalk link.
9. On clicking "Create", host user moves to "Post Detail" page that is created.

### Create**: Failure**

1. Host user is on the "New Post" page.
2. Host user selects an **exercises type.**
3. Host user fills out the **title** of the post
4. Host user fills out an additional **description** for the post.
5. Using the map API, host user sets up a **place** to meet
6. Host user sets the **minimum number** of people required for opening a Kakaotalk Open Chat for participants.
7. Host user sets the **maximum number** of people that can join.
8. Host user sets the **date and time** to meet.
9. Host user sets the **deadline** for recruitment.
10. Host user enters **the open chat kakaotalk link** they created for their appointments.
11. On clicking "**Create**" button.
12. An alert message pops up informing the host user that there is a post with conflicting appointment time among the posts the host has created.

**Exceptions:**

1. Same as Scenario 1.

**Acceptance Tests:**

1. Same as Scenario 1.
2. On closing the alert pop-up, the host user should return to "My page" page.

## 3.  Minimum number of people in the room is met [Host]

---

### Actors

---

User who wants to gather people to exercise with

### Precondition

---

The number of participants joined in the post exceeded the minimum number set by the host.

### Trigger

---

A notification is sent to the host informing that the minimum number of people has joined, and when the host clicks the notification, the host moves to the post created by himself/herself.

### Scenario

---

### Share Open Chat**: Success**

1. On the "Post Detail" page, the host chooses whether to stop recruiting and make the post private by clicking the toggle button.
2. If the host wants to continue recruiting until the maximum number is met, the host doesn't click the toggle button.
3. If the host wants to stop recruiting as the minimum number of people is met and clicks the toggle button, a modal pops up asking if the host confirms to make the post private.
4. The host shares a link of the KakaoTalk Open Chat via the comment section, which after changing the post to private only the participants can see.

**Exceptions:**

1. Host user does not click the toggle button to change to a private post by the end of the recruitment deadline.
2. Host user clicks the toggle button to change to a private post, but does not share the Open Chat link.

**Acceptance Tests:**

1. Given the host user chose to stop recruiting and make post private by clicking the toggle button, the comments are only visible to the participants.
2. Given the host user creates a KakaoTalk Open Chat for communication between participants, the link shared to the comment section is visible to the participants.

## 4.  Search for an exercise event to join [Guest]

---

### Actors

---

User who wants to play basketball on this weekend and is looking for an exercise event to join at preferable time and location.

### Precondition

---

The user has to be registered and be logged in.

### Trigger

---

User lands on the main page.

### Scenario

---

### **Search: Success**

1. User is on the "Main" page.
2. User clicks on the "Filter" button.
3. User clicks on the "Date" button in the Filter modal.
4. User selects a date from the small popped up calendar modal.
5. User clicks on the "Exercise Type" button in the Filter modal.
6. User checks on the checkbox of "Basketball" among the list of checkboxes shown.
7. User clicks on the "Location" button in the Filter modal.
8. User pins a location from the map API shown.
9. User clicks on the "Sort By" button and selects "Distance" from the option.
10. User clicks on the "Apply Filter" button.
11. Upon clicking a post from the list of posts generated, user moves to the "Post Detail" page.

**Exceptions:**

1. User selects a date earlier than the current date.
2. User pins a location on a place outside the service area(Seoul).

**Acceptance Tests:**

1. Given the user applied date filter as today or a date later than today, and pinned a location inside the boundary of the service area, upon clicking the "Apply Filter" button a list of posts that meets the conditions are generated.
2. Upon clicking one of the posts in the list, user moves to the "Post Detail" page of the corresponding post.

### Search**: Failure**

1. User is on the "Main" page.
2. User clicks on the "Filter" button.
3. User clicks on the "Date" button in the Filter modal.
4. User selects a date from the small popped up calendar modal.
5. User clicks on the "Exercise Type" button in the Filter modal.
6. User checks on the checkbox of "Basketball" among the list of checkboxes shown.
7. User clicks on the "Location" button in the Filter modal.
8. User pins a location from the map API shown.
9. User clicks on the "Sort By" button and selects "Distance" from the option.
10. User clicks on the "Apply Filter" button.
11. A modal pops up informing the user that there are no post that meets the applied conditions.

**Exceptions:**

1. Same as Scenario 1

**Acceptance Tests:**

1. Upon closing the modal, user is redirected to the "Main" page with the default recommended posts list shown.

## 5. Users can see the features of the post at a glance with automatic tagging through ML feature [Host, Guest]

---

### Actors

---

Users who want to see the features of the post at a glance

### Precondition

---

The user has to be registered and be logged in. And the user created the new post.

### Trigger

---

User click create button with post information on New Post page

### Scenario

---

### **Search: Success**

1. User is on the "New Post" page.
2. User clicks on the "Create" button.
3. As the user moves to the detail page of the post just made, 3 words corresponding to the keyword are automatically tagged based on the result of text mining the description.
4. The automatically generated tags are visible on both the main page and the post detail page.

**Acceptance Tests:**

1. Given user clicks on "Create" button, they should get proper tags for their post they just created.

# The story of future iterations

---

1. Users who want to update their profile.
2. Review Page : After a user exercise with participants, they can leave a compliment or review of the host and other participants about their manners etc.
3. Stories of users who want to follow other users, so that their posts (of which the host is the user they follow) are exposed prior to others.

# User Interface Requirements

---

<img width="691" alt="Screen Shot 2021-10-29 at 1 26 15 PM" src="https://user-images.githubusercontent.com/55077010/139395307-55ac7623-0197-4194-a33b-36b71122607a.png">

## 1. Intro Page

- LoginForm : form
- LoginButton : button
- SignUpButton : button

## 2. Sign Up Page

- SignUpForm : form
- SignUpButton : button

## 3. On-boarding Page

- OnboardingForm : form
- ConfirmButton : button

## 4. User Profile Page

- introduction : text
- PreferredExercises : text
- Compliment-badges : image
- EditButton : button

## 5. Main Page

- NewPostButton : button
- MypageButton : button
- FilterForm : form
- PostInfos : Post Component

## 6. New Post Page

- ExerciseType : selection
- Title : input
- AppointTime : form
- NumberOfPeople : selection
- SetPlace : button
- Description : input
- CreatePostButton : button

## 7. Post Detail Page

- ExerciseType : text
- Title : text
- AppointTime : text
- NumberOfPeople : text
- PlaceInfo : img
- Description : text
- ParticipateButton : button
- CommentInput : input
- Comments : Comments component
- CommentCreateButton : button

## 8. My Appointment Page

- AppointmentInfo : text
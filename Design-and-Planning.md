# Design and Planning

# Woondongjang

---

Team 6 - 박은만, 백승렬, 배주영, 이경원

# Document Revision History

---

Rev. 1.0 2021-10-26 - Initial version

# System Architecture

---

![SWPP-Team6-Page-1 drawio_(1)](https://user-images.githubusercontent.com/55077010/139797313-a59819b1-6b85-47ab-b9e8-05d1f079c030.png)


# Design Detail

---

## Service Flow(Internal Interface)

---

**For host users,**

![11](https://user-images.githubusercontent.com/55077010/139797436-0a6ddedb-0514-4737-a5d5-eda5e205018a.png)

![22](https://user-images.githubusercontent.com/55077010/139797444-401654b5-46de-4792-99ab-c356df171034.png)

**For non-host users,**

![33](https://user-images.githubusercontent.com/55077010/139797446-282cfd0f-d355-4770-b918-a1bb769ea010.png)

![44](https://user-images.githubusercontent.com/55077010/139797448-f4ecc651-8303-4563-bdc3-29f0ef2ec651.png)

## Entity Relationship Diagram

---

[Link](https://dbdiagram.io/d/617c0fdcfa17df5ea6754287)
<img width="950" alt="스크린샷 2021-11-02 오후 3 34 42" src="https://user-images.githubusercontent.com/55077010/139797635-bb5cf137-c9f0-497e-b6bb-f73a5242b453.png">

## REST API

---

![Untitled](https://user-images.githubusercontent.com/55077010/139797725-ca4def87-4555-44e5-a223-4d1b679a33dc.png)

[Link](https://app.swaggerhub.com/apis-docs/woondongjang/woondongjang/1.0.0)

## Http Data Format

---

<img width="719" alt="Screen_Shot_2021-10-30_at_5 51 47_PM" src="https://user-images.githubusercontent.com/55077010/139797780-42212b07-133b-41e1-8018-de6e8c65ccdf.png">


<img width="719" alt="Screen_Shot_2021-10-30_at_5 51 57_PM" src="https://user-images.githubusercontent.com/55077010/139797833-8e5c7bb9-12ec-4af5-893d-f27dbe572550.png">


<img width="719" alt="Screen_Shot_2021-10-30_at_5 52 51_PM" src="https://user-images.githubusercontent.com/55077010/139797871-5b7c8ddf-1b7d-4d1a-a2d9-009a3c215b98.png">


<img width="719" alt="Screen_Shot_2021-10-30_at_5 53 04_PM" src="https://user-images.githubusercontent.com/55077010/139797902-42c5a648-d895-42dc-81d4-3ac21edf8e11.png">


<img width="719" alt="Screen_Shot_2021-10-30_at_5 53 53_PM" src="https://user-images.githubusercontent.com/55077010/139797937-acfe4b38-6af7-4ea8-b08a-b79e84406a48.png">


<img width="719" alt="Screen_Shot_2021-10-30_at_5 54 01_PM" src="https://user-images.githubusercontent.com/55077010/139797966-229f9bb7-12f6-46f5-bd46-b877d83f85bc.png">


<img width="1434" alt="Screen_Shot_2021-10-30_at_5 52 16_PM" src="https://user-images.githubusercontent.com/55077010/139798002-e08b248d-5599-4dd5-9d44-a2a66560d633.png">


<img width="1440" alt="Screen_Shot_2021-10-30_at_5 55 53_PM" src="https://user-images.githubusercontent.com/55077010/139798065-0115ee0a-4d06-44ff-abe9-2b09540fb4e8.png">


<img width="1431" alt="Screen_Shot_2021-10-30_at_5 52 02_PM" src="https://user-images.githubusercontent.com/55077010/139798094-7cb29fa8-4892-4a75-90f2-9c3d34b5887a.png">


<img width="1435" alt="Screen_Shot_2021-10-30_at_5 51 49_PM" src="https://user-images.githubusercontent.com/55077010/139798141-e71f60d1-50d8-4fd5-af0a-3a3cc535512c.png">


<img width="1434" alt="Screen_Shot_2021-10-30_at_5 51 33_PM" src="https://user-images.githubusercontent.com/55077010/139798185-22b6cae4-1162-4273-a7bd-75f1c7d73f7f.png">


<img width="1431" alt="Screen_Shot_2021-10-30_at_5 51 18_PM" src="https://user-images.githubusercontent.com/55077010/139798221-24654a58-31ea-4239-bb08-e2cfc7212567.png">


<img width="1429" alt="Screen_Shot_2021-10-30_at_5 50 49_PM" src="https://user-images.githubusercontent.com/55077010/139798254-f26a29a3-f6b4-417d-8c27-618fd0d92733.png">


<img width="1437" alt="Screen_Shot_2021-10-30_at_5 50 20_PM" src="https://user-images.githubusercontent.com/55077010/139798289-88e40320-257f-42fc-98de-c6b7ba2ed007.png">


## Controller

---

![SWPP-Team6-Page-4 drawio](https://user-images.githubusercontent.com/55077010/139798323-fb1a20ee-f009-486b-ba77-8faa927e5741.png)

Left side is view part (frontend, detailed description is below) and right side is model part (backend). Left-to-right represents http request from view, and right-to-left arrow represents http response with data.

## Service UI (External Interface)

---

![Frame_88](https://user-images.githubusercontent.com/55077010/139798370-fd42e7a5-0d2d-4c79-a439-9191db5b4335.png)


### Functionality and requirements

- **Sign In Page ('/users/signin')**
    - Functionality
        - Introduction & explanation of service, log in, move to sign up page
    - Requirements
        - On clicking Login with KakaoTalk button, user moves to Main Page
        - User inputs email and password
            - On clicking Log In button, user moves to the Main Page
        - On clicking Sign Up button, user moves to Sign Up page
- **Sign Up Page ('/users/signup')**
    - Funtionality
        - provides two ways to sign up, either by id and password or by social login account
    - Requirements
        - User inputs email, password, confirm password
            - On clicking Sign Up button, user moves to Onboarding Page
        - On clicking Sign Up with KakaoTalk button, user proceeds to social log in page made by KakaoTalk
            - upon logging in, user moves to Onboarding Page
- **Onboarding Page ('/users/signup')**
    - Funtionality
        - User verifies current location and fills in extra information needed for using the service
    - Requirements
        - On clicking Verify Location button, user is located by IP, and the location is auto-filled in
        - User inputs Introduction, selects one or more Preferred Exercise
        - On clicking Done button, user moves to Main Page
- **Main Page ('/main')**
    - Functionality
        - Shows user the current available recruiting posts, according to the filter that the user sets
        - Allows user to create his/her own recruit post
        - Allows user to move to User Profile Page and Appointments Page
    - Requirements
        - On clicking a post, user moves to Post Detail Page
        - Upon setting filter, displays posts that fits in the criteria
        - On clicking New Post button, user moves to Post Create Page
        - On clicking My Page button, small modal containing three buttons pops up
            - On clicking my profile button, user moves to Profile Page
            - On clicking my appointments button, user moves to Appointments Page
            - On clicking sign out button, user is signed out and redirected to Sign In Page
        - On clicking Alert button, small modal shows up containing information about
            - participation of a user to a post that he/she created
            - participation of another user to a post that he/she is participating
            - completion of recruiting to a post that he/she is participating
            - On clicking an alert, user moves to the corresponding Post Detail Page
- **Post Create Page ('/posts')**
    - Functionality
        - Allows user to create his/her own recruiting post by setting the information required
    - Requirements
        - User selects exercise type, appointment time, the minimum and the maximum number of people to recruit, appointment location
        - User fills in title and description
        - On clicking Done, post is created and user moves to Post Detail Page of the created post
- **Post Detail Page ('/posts/<post_id>')**
    - Functionality
        - Shows detailed information of the recruiting post
        - Allows non-host users to participate
        - Allows host user to delete the post if there is no participants
        - Allows users to communicate through comments
        - Allows users to move to host's profile page
        - Allows host user to make the post private if the minimum number of people to recruit has been met
    - Requirements
        - If user is not the host, on clicking participate button, user is added to the participant list
            - Corresponding post is added to Appointments Page
        - If user is the host, on clicking delete button, post is deleted and user moves to Main Page
            - Delete button is disabled if there is a participant
        - User fills in comment input
            - On clicking create, comment is added to the comments list
        - On clicking author profile, user moves to Profile Page
        - On clicking edit button, user moves to Post Edit Page
- **Post Edit Page ('/posts/<post_id>')**
    - Functionality
        - Allows users to edit post information.
    - Requirements
        - If there is no participant yet, user can change every information including appointment time and place
        - If there is no participants, host user can change post information.
        - If there is participants, host user can change title and description of the post.
        - On clicking cancel button, user is redirected to PostDetailPage without any change to post.
        - On clicking done button, the post is saved with edited title and description.
            - User is moved to Post Detail Page
- **Appointments Page ('/appointments')**
    - Functionality
        - Shows list of posts that the user is participating, and provides redirection to the corresponding Post Detail Page
    - Requirements
        - On clicking an appointment, user moves to the corresponding Post Detail Page
- **Profile Page ('/profile/:id')**
    - Functionality
        - Shows the current information about a user.
        - If the user is viewing his/her own Profile page, edit button is exposed.
    - Requirements
        - On clicking done, user moves to Main Page
        - On clicking edit, user moves to Profile Edit Page.
- **Profile Edit Page ('/profile/:id/edit')**
    - Functionality
        - allows users to change their introduction and preferred exercises settings
    - Requirements
        - User modifies introduction or preferred exercises, or both
        - On clicking done, the modification is saved to the user's profile and user is redirected to Profile Page

## Frontend Components

---

![SWPP-Team6-Page-2 drawio_(11)](https://user-images.githubusercontent.com/55077010/139798416-b45986a2-4b21-4df4-a3a6-a9f08f628eb1.png)


## Frontend Algorithms

### Component

1. isAuthenticated
    - Check the user is logged in by calling backend api, and redirect to SignInPage if user is not signed in.
2. SignInPage
    - onClickSignIn(username: string, password: string): Call backend signin api. If sign-in is accepted, redirect to the MainPage. If sign-in is rejected, alert the user.
    - onClickSignUp(): Redirect to SignUpPage.
    - onClickSignInWithKakao():
3. SignUpPage
    - onClickSignIn(): Redirect to SignInPage.
    - onClickSignUp(username: string, password: string): Make a new user. If username is already used, alert the user to use another username. If sign up is successful, redirect to the OnboardingPage.
    - onClickSignUpWithKakao(): Handle user sign up with Kakao Oauth.
4. OnboardingPage
    - onClickVerifyLocation(): Get user's current location with geolocation api and set user's regional information on his/her profile with Kakao map api.
    - onClickDone(): Redirect to the MainPage if preferred exercise is selected. If preferred exercise is not selected, alert the user.
5. MainPage
    - onClickPost(postId: number): Redirect to the PostDetailPage of the corresponding post.
    - onClickNewPost(): Redirect to the PostCreatePage.
    - onClickAlert(): Open a subcomponent Alert as a modal.
    - onClickMyPage(): Open a subcomponent MyPage as a modal.
    - onClickApplyFilter(selectedInfo: string):  Filter and sort posts according to the selected criteria.
6. PostCreatePage
    - onClickDone(): Send a POST request to backend api with a form containing exercise type, title, appointment time, min and max number of people, place, description and host information. If there is an empty input, alert the user to fill in the input and request will not be sent.
7. PostDetailPage
    - onClickHostProfile(userId: number): Redirect to host user's Profile Page.
    - onClickParticipate(postId: number, userId: number): Update participation information of user and post.
    - onClickEdit(postId: number): Redirect host user to PostEditPage of corresponding post.
    - onClickDelete(postId: number): Send a DELETE request to backend api. If there is a participant, host user cannot delete the post.
    - onClickCommentCreate(comment: string, userId: number): Send a POST request to backend api to create a new comment.
8. PostEditPage
    - onClickCancel(): Redirect user to PostDetailPage of corresponding post.
    - onClickDone(changed Info: object): Send a PATCH request to backend api. If no inputs are changed, request will not be sent and redirect host user to PostDetailPage.
9. AppointmentsPage
    - onClickAppointment(postId: number): Redirect user to PostDetailPage of corresponding post.
10. ProfilePage
    - onClickEdit(userId: number): Redirect user to ProfileEditPage.
    - onClickDone(): Redirect user to MainPage.
11. ProfileEditPage
    - onClickChangeLocation(): Get user's current location with geolocation api and Kakao map api.
    - onClickCancel(): Redirect user to his/her ProfilePage.
    - onClickDone(changedInfo: object): Send a PATCH request to backend api. If no inputs are changed, request will not be sent and redirect user to his/her ProfilePage.

### Subcomponent

1. Alert
    - onClickMessage(postId: number): Redirect user to corresponding PostDetailPage.
    - onClickClose(): Close Alert modal.
2. MyPage
    - onClickMyProfile(userId: number): Redirect user to his/her ProfilePage.
    - onClickMyAppointments(userId: number): Redirect user to his/her AppointmentsPage.
    - onClickSignOut(userId: number): Sign out user and redirect to SignInPage.
    - onClickClose(): Close MyPage modal.

# Implementation Plan

---

## Frontend

---

[Frontend Implementation plan](https://www.notion.so/27d7932bbd514bd8a8867a930e629d93)


## Backend

---

[Backend Implementation plan](https://www.notion.so/699f460422534046b9abfc7e51eb50b0)

# Testing Plan

---

- Unit Testing
    
    Every components and modules should be tested. In each sprint, we would test implemented modules by following frameworks. We expect the code coverage is over 80%.
    
    - React: Jest & Enzyme
    - Django: Python unit test

- Functional Testing
    
    Every APIs should be tested. We will use following frameworks and mock data for the test. In sprint 3, we would cover test RESTful API about post and comment. In sprint 4, we would test RESTful API about user and authentication.
    
    - React: Jest & Enzyme
    - Django: Python unit test

- Acceptance & Integration Testing
    
    For acceptance testing, we would use Cucumber. We would do acceptance testing in sprint 5 with user stories that we already wrote in sprint 1. For integration testing, we will use Travis CI.
    
    - Acceptance Testing: Cucumber
    - Integration Testing: Travis CI
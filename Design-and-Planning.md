# Design and Planning

# Woondongjang

---

Team 6 - 박은만, 백승렬, 배주영, 이경원

# Document Revision History

---

<aside>

📍 Rev. 1.0 2021-10-26 - Initial version <br>
📍 Rev. 1.1 2021-11-11 - Minor Fix on ERD, REST API, Http Data Format, ML features

</aside>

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

[Link](https://dbdiagram.io/d/618158fed5d522682df55bfb)

<img width="1199" alt="스크린샷_2021-11-11_오후_8 36 10" src="https://user-images.githubusercontent.com/55077010/142141145-864a6385-b7a1-47a3-a236-76ca82f61b3b.png">


## REST API

---

[REST API](https://www.notion.so/24af99e0039e4afa9473d83fce143128)
<img width="702" alt="스크린샷 2021-11-17 오후 2 27 29" src="https://user-images.githubusercontent.com/55077010/142140297-7f3ad9ac-62a0-40e9-bab9-3936e18551c3.png">


## Http Data Format

- **POST /users/signup**
    - request body
    
    ```json
    {
        "username": "username1",
        "password": "password1",
        "nickname": "닉네임1",
        "latitude": 37.47880163846696,
        "longitude": 126.94494429645442,
        "gu": "구1",
        "dong": "동1",
        "gender": "MALE",
        "introduction" : "안녕하세요",
        "preferred_exercise" : [ {
   			          "exercise_name" : "축구",										 
                                  "skill_level" : "상"},
                                 {									 
                                  "exercise_name" : "농구",   												 
                                  "skill_level" : "중"}
    				]
    }
    ```
    
- **POST /users/signin**
    - response body
    
    ```json
    {
      "user_id": 0
      "nickname": "string"
      "latitude": 0
      "longitude": 0
      "gu": "string"
      "dong": "string"
      "gender": "string"
    }
    ```
    
- **GET /users/<user_id>**
    - participating post는 참가 중, 승인 대기 중, 거절됨 순으로
    - hosting post는 모집 완료, 모집 중 순으로
    - 각각 스테이터스 안에서는 meet_at이 가까운 순으로
    
    ```json
    {
      "user_id": 1,
      "nickname": "농구가하고싶어요선생님",
      "gu": "관악구",
      "dong": "봉천동",
      "gender": "남",
      "introduction": "농구를 사랑하는 20대 후반 직장인입니다. 10대 때 한창 열심히 하다 최근에 다시 열정을 불태우고 있어요🔥",
      "user_exercise": [
        {
          "exercise": "농구",
          "skill_level": "고급"
        },
        {
          "exercise": "축구",
          "skill_level": "중급"
        }
      ],
    	"participating_post": [
    	  {
    	    "post_id": 1,
    	    "title": "포스트 테스트1",
    	    "meet_at": "내일",
    	    "place": "잠실종합운동장",
    	    "status": "참가 중"
    	  },
    	  {
    	    "post_id": 2,
    	    "title": "포스트 테스트2",
    	    "meet_at": "모레",
    	    "place": "서울대학교 대운동장",
    	    "status": "승인 대기 중"
    	  },
    	],
    	"hosting_post": [
    	  {
    	    "post_id": 4,
    	    "title": "포스트 테스트4",
    	    "meet_at": "내일",
    	    "place": "잠실종합운동장",
    	    "status": "모집 완료"
    	  },
    	  {
    	    "post_id": 5,
    	    "title": "포스트 테스트5",
    	    "meet_at": "모레",
    	    "place": "서울대학교 대운동장",
    	    "status": "모집 중"
    	  },
    	]
    }
    ```
    

---

- **GET /posts/**
    - response body
        
        ```json
        {
            [
                {
        	    "post_id": 0,
                    "host_id": 0,
                    "exercise_name": "string",
        	    "expected_level": "string",
                    "title": "string",
                    "description": "string",
                    "meet_at": "datetime",
                    "min_capacity": 0,
        	    "max_capacity": 0,
                    "member_count": 0,
                    "place": {
                        "name": "string",
                        "latitude": 0,
                        "longitude": 0,
                        "gu": "string",
                        "dong": "string",
                        "address": "string",
                        "telephone": 0
                    },
                    "kakaotalk_link": "string",
                    "status": "string",
                    "keywords" : ["string", "string", "string"]
                }
            ]
        }
        ```
        
- **POST /posts/**
    - test_data
        
        ```json
        [
        	{
        		"exercise_name" : "농구",
        		"expected_level": "상",
        		"title" : "고수들끼리 뜨겁게 땀 한 번 흘려보아요~",
        		"description" : "농구한지 10년 정도 되었구요, 길거리 농구 많이 했습니다. 제가 새로운 사람들이랑 같이 땀흘리는거 좋아해서 같이 즐기실 고수님들 모집해봅니다. 제가 워낙 활발한 스타일이라 어색할 거 생각하지 마시고 편하게 참가 신청 해주세요!!!",
        		"meet_at" : "2021-11-22 20:00",
        		"min_capacity" : 3,
        		"max_capacity" : 6,
        		"place" : {
        			    "name": "도림천", 
        			    "latitude": 37.12345, 
        			    "longitude": 127.12355,
        			    "gu" : "관악구",
        			    "dong" : "신림동",
        			    "address" : "서울시 서초구 서초3동 남분순환로 323길", 
        			    "telephone" : "02-525-0854"
        							},
        		"kakaotalk_link" : "test_kakaotalk_link_123412"
        	},
        	{
        		"exercise_name" : "테니스",
        		"expected_level": "중",
        		"title" : "평일 저녁 복식 두 분 구합니다",
        		"description" : "일단 저랑 다른 한 명은 복식 팀으로 채워져 있는 상태구요, 같이 치실 복식으로 치실 분 두 분 구합니다. 코트 예약이 편해서 일단 저희 대학 내 코트로 잡았는데 적당히 조정 가능해요! 가능하면 앞으로 두고두고 종종 같이 치실 수 있는 분이시면 좋을 것 같습니다 ㅎㅎ",
        		"meet_at" : "2021-12-01 19:30",
        		"min_capacity" : 2,
        		"max_capacity" : 2,
        		"place" : {
        			    "name": "서울대학교 경영대학 테니스코트", 
        			    "latitude": 37.12345, 
        			    "longitude": 127.12355,
        			    "gu" : "관악구",
        			    "dong" : "신림동",
        		            "address" : "서울시 관악구 신림동 산 50", 
        			    "telephone" : "010-1231-1222"
        							},
        		"kakaotalk_link" : "test_kakaotalk_link_1513532"
        	},
        	{
        		"exercise_name" : "축구",
        		"expected_level": "상관 없음",
        		"title" : "11대 11 게임에 인원 채워주실 분 구합니다",
        		"description" : "일요일에 동호회에서 11대 11로 풀코트 게임을 하려고 하는데 인원이 조금 비어서 같이 하실 분 구해봅니다. 실력은 상관없구요, 다들 친절하니 편하게 오셔서 같이 즐기셨으면 좋겠습니다. 인연이 되면 앞으로도 같이 할 수 있게 되면 좋을 것 같아요 ㅎㅎㅎ",
        		"meet_at" : "2021-12-21 10:00",
        		"min_capacity" : 0,
        		"max_capacity" : 0,
        		"place" : {
        	                    "name": "방배운동장", 
        			    "latitude": 37.12345, 
        			    "longitude": 127.12355,
        			    "gu" : "서초구",
        		            "dong" : "방배동",
        			    "address" : "서울시 서초구 방배동 124", 
        			    "telephone" : "010-2245-4453"
        								},
        		"kakaotalk_link" : "test_kakaotalk_link_43987314"
        	},
        	{
        		"exercise_name" : "축구",
        		"expected_level": "중",
        		"title" : "이번 주말에 축구 한판 하실 분 구해요",
        		"description" : "안녕하세요~ 이번 주말에 잠실에서 축구 함께 하실 분 구하고 있습니다! 저희가 다 활발한 편이어서 MBTI E에 해당하는 분들이 오시면 좋을 것 같아요! 뒷풀이도 예정하고 있으니 많은 참여 부탁드립니다!",
        		"meet_at" : "2021-01-21 11:22",
        		"min_capacity" : 0,
        		"max_capacity" : 0,
        		"place" : {
        			    "name": "잠실종합운동장", 
        		            "latitude": 37.12345, 
        		            "longitude": 127.12355,
        			    "gu" : "서초구",
        			    "dong" : "서초동",
        			    "address" : "서울시 서초구 서초3동 남부순환로 323길", 
        			    "telephone" : "02-525-0854"
        			    },
        		"kakaotalk_link" : "test_kakaotalk_link"
        	}
        ]
        ```
        
    - request body
        
        ```json
        {
        	"exercise_name" : "축구",
        	"expected_level": "중",
        	"title" : "이번 주말에 축구 한판 하실 분 구해요",
        	"description" : "안녕하세요~ 이번 주말에 잠실에서 축구 함께 하실 분 구하고 있습니다! 저희가 다 활발한 편이어서 MBTI E에 해당하는 분들이 오시면 좋을 것 같아요! 뒷풀이도 예정하고 있으니 많은 참여 부탁드립니다!",
        	"meet_at" : "2021-01-21 11:22",
        	"min_capacity" : 0,
        	"max_capacity" : 0,
        	"place" : {
        		    "name": "잠실종합운동장", 
        		    "latitude": 37.12345, 
        		    "longitude": 127.12355,
        		    "gu" : "서초구",
        		    "dong" : "서초동",
        		    "address" : "서울시 서초구 서초3동 남부순환로 323길", 
        		    "telephone" : "02-525-0854"
        		  },
        	"kakaotalk_link" : "test_kakaotalk_link"
        }
        ```
        
    - response body
        
        ```json
        {
            "post_id": 5,
            "host_id": 1,
            "exercise_name": "축구",
        		"expected_level": "중",
            "title": "이번 주말에 축구 한판 하실 분 구해요",
            "description": "안녕하세요~ 이번 주말에 잠실에서 축구 함께 하실 분 구하고 있습니다! 저희가 다 활발한 편이어서 MBTI E에 해당하는 분들이 오시면 좋을 것 같아요! 뒷풀이도 예정하고 있으니 많은 참여 부탁드립니다!",
            "meet_at": "2021-01-21 11:22:34",
            "place": {
                "latitude": 37.12345,
                "longitude": 127.12355,
                "gu": "서초구",
                "dong": "서초동",
                "name": "잠실종합운동장",
                "address": "서울시 서초구 서초3동 남분순환로 323길",
                "telephone": "02-525-0854"
            },
            "capacity": 0,
            "member_count": 0,
            "kakaotalk_link": "test_kakaotalk_link",
            "status": "모집 중",
            "keywords": [
                "뒷풀이",
                "이번 주말",
                "MBTI E"
            ]
        }
        ```
        

---

- **GET /posts/<post_id>**
    - response body
        
        ```json
        {
        	"post_id": 0,
        	"host_id": 0,
        	"exercise_name": "string",
        	"title": "string",
        	"description": "string",
        	"meet_at": "datetime",
        	"min_capacity": 0,
        	"max_capacity": 0,
        	"member_count": 0,
        	"place": {
        	    "name": "string",
        	    "latitude": 0,
        	    "longitude": 0,
        	    "gu": "string",
        	    "dong": "string",
        	    "address": "string",
        	    "telephone": 0
        	},
        	"kakaotalk_link": "string",
        	"status": "string",
        	"keywords" : ["string", "string", "string"]
        }
        
        ```
        
- **PATCH /posts/<post_id>**
    - request body
        
        ```json
        {
        	"title" : "string",
        	"description" : "string"
        }
        ```
        
    - response body
        
        ```json
        {
        	"post_id" : 0,
        	"host_id" : 0,
        	"title" : "string",
        	"description" : "string"
        }
        ```
        
- **DELETE /posts/<post_id>**
    
    

---

- **GET /posts/<post_id>/comment/**
    - response body
        
        ```json
        {
        	"post_id" : 0,
        	"content" : "string",
        	"author_id" : 0
        }
        
        ```
        
- **POST /posts/<post_id>/comment/**
    - request body
        
        ```json
        {
        	"content" : "string"
        }
        
        ```
        

---

- **GET /comments/<comment_id>**
    - response body
        
        ```json
        {
        	"post_id" : 0,
        	"content" : "string",
        	"author_id" : 0
        }
        
        ```
        
- **PATCH /comments/<comment_id>**
    - request body
        
        ```json
        {
        	"content" : "string"
        }
        
        ```
        
- **DELETE /comments/<comment_id>**
    
    그냥 delete
    

---

## Controller

---

<img width="530" alt="스크린샷_2021-11-11_오후_10 14 46" src="https://user-images.githubusercontent.com/55077010/142141742-8d06e3dd-e434-4a13-9354-b321d508f2ae.png">


Left side is view part (frontend, detailed description is below) and right side is model part (backend). Left-to-right represents http request from view, and right-to-left arrow represents http response with data.

## Service UI (External Interface)

---

![Frame_88](https://user-images.githubusercontent.com/55077010/142141772-9bde775c-ad31-4935-8393-9c107a549ba0.png)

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
    - Funtionality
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

![SWPP-Team6-Page-2 drawio_(11)](https://user-images.githubusercontent.com/55077010/142141802-183ed592-8e3d-4706-89f1-d0174659ddfe.png)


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

## Implementation plan

---

[Implementation plan](https://www.notion.so/27d7932bbd514bd8a8867a930e629d93)
<img width="517" alt="스크린샷 2021-11-27 오후 5 57 08" src="https://user-images.githubusercontent.com/55077010/143675022-ac159bcc-61ad-44e4-9c86-e1968f590118.png">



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
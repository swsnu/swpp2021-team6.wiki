# Project Description
WoonDongJang is a service that helps people find neighbors to exercise with near their homes. A lot of people are looking for someone to exercise with. And they usually prefer to exercise close to home without going far. That is why WoonDongJang focuses on two keywords, exercise and neighborhood.

# Demo plan
## 1. New Post Page
### TEST:
1. Register new post with all required fields filled.
2. Register new post with some required fields unfilled.

### TEST:
1. create new post 버튼을 눌러서 New Post Page로 이동
2. exercise type, title, appointment_time, capacity, place, description 정보를 입력
3. Done 버튼을 눌렀을 때 main page로 돌아가면서 제대로 post가 생성되었는지 확인

## 2. Post Detail Page
생성된 post의 detail이 제대로 보이는지 확인
### TEST:
1. post의 detail들이 다 잘 보이는지 확인
2. 댓글이 잘 달리는지 확인.
3. 내가 단 댓글에는 수정/삭제 권한이 주어지는지 확인
4. host가 아닌 post를 보는 경우 participate 버튼을 누르면 kakaotalk_link가 잘 뜨고 나의 대기 약속 목록에 추가되며 open chat link가 post에 뜨는지 확인

## 3. Profile Page
본인의 profile page로 landing했을 때, 나의 위치, introduction, preferred exercise 등의 정보와 내가 잡은 appointment의 list들이 떠야 한다.
Shows information about the user. If the user is viewing 
1. 나의 profile page에 landing했을 때 회원가입했을 때 입력한 정보들이 잘 보이는지 확인.
2. 다른 사람의 profile을 보고자 할 때는 My appointment관련된 정보를 제외하고 나머지 정보들만 보이는지 확인.

## 4. Main Page
The page that is shown when logged in, to access other post detail pages.
1. Check if posts are sorted in descending order of appointment time as default.
2. Click a post to redirect to the post detail page.
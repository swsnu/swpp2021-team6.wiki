# Project Description
WoonDongJang is a service that helps people find neighbors to exercise with near their homes. A lot of people are looking for someone to exercise with. And they usually prefer to exercise close to home without going far. That is why WoonDongJang focuses on two keywords, exercise and neighborhood.

# Demo plan
## 1. New Post Page
The page for creating a new post.
### TEST:
1. Register new post with all required fields filled.
2. Register new post with some required fields unfilled.
3. On clicking done button with all the required fields filled, user is directed to the post detail page of the new post created.

## 2. Post Detail Page
Shows all the details about the post and allows host user to approve or deny participation requests. A guest user can apply for participation via participate button, and all users can communicate through the comment section.

### TEST:
1. Check if all the details about the post is shown properly.
2. Write comment and click post button to create comment.
3. For the author of the comment, click delete comment button to delete or click edit button to edit comment.
4. For the host user, click edit post button to redirect to Post Edit page.
5. For the host user, click on the participants list to see approved participants and pending participants.
6. Click approve button to approve a participant's participation.
7. For the guest user, click participate button to see an alert saying "communicate with the host user through the Kakaktalk open chat to get approval" with the open chat link.

## 3. My Profile Page
Shows information about the logged-in user, including profile settings and the participating posts.
### TEST:
1. Check if all the information is shown properly.
2. Click the edit button to redirect to the Profile Edit page.
3. Click one of the posts in the participation list to redirect to the corresponding Post Detail page.

## 4. Main Page
The page that is first shown when logged in, to look for and to access other Post Detail pages.
### TEST:
1. Check if posts are sorted in descending order of appointment time as default.
2. Click a post to redirect to the post detail page.
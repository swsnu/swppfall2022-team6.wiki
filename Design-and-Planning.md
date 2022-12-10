# Design and Planning Document

Rev. 1.0 2022-10-28 - Initial version   
Rev. 1.1 2022-11-12 - Sprint 3 version   
Rev. 1.2 2022-11-26 - Sprint 4 version
* Changes   
    Edited System Architecture, View, Frontend Components by adding Hash Feed page
Rev. 1.3 2022-12-10 - Sprint 5 version
* Changes   
    Edited Model and DB Diagram by adding the location field, and Frontend Components by adding setUserMainBadge

### SWPP2022 Team 6

Minyeong Kim <[kmy17518@snu.ac.kr](mailto:kmy17518@snu.ac.kr)>       Cheeun Lim <[ice6880@snu.ac.kr](mailto:ice6880@snu.ac.kr)>    
Yoonsang Lee <[lysianthus@snu.ac.kr](mailto:lysianthus@snu.ac.kr)>       Seoyoon Moon <[mrn538@snu.ac.kr](mailto:mrn538@snu.ac.kr)>

## System Architecture

Fig 1. represents the overall model-view-controller architecture of NowSee. There are 6 models and 8 views. Views are composed of several subcomponents.

![MVC](https://user-images.githubusercontent.com/70987936/204071896-f800164a-1513-45a8-b97f-7584d8235e33.jpeg)

Fig 1. NowSee MVT architecture

### Model
![Untitled](https://user-images.githubusercontent.com/68627571/198752539-3c38692f-9f21-446f-9642-6ed6c00da620.png)
Fig 2. ER Diagram

Fig 2 describes ER diagram of our model. Rectangles represent entities, diamond shape represent relationship set, and the number next to the line represent mapping cardinality constraints (min..max). Attributes are listed in each entity, and attribute types are specified next to the name. Underlined attributes are primary keys.

![NowSee_DB_diagram](https://user-images.githubusercontent.com/68627571/198752554-07cf6595-b861-4cb9-bdc7-4a1e768e3fbb.png)
Fig 3. DB Diagram

![relations (1)](https://user-images.githubusercontent.com/69717995/204072625-4f6208ed-89ef-4347-9df9-7b50befb6260.png)
Fig 4. Relation schema diagram

Fig 3, 4 are the schema of our DB. Each rectangle represents an entity, and the following names stand for fields. The field type is specified next to the field name, and the underlined fields are primary keys, which should be unique. Lines between entities are relations, indicating the relationship is rather 1:1 or N:1. We created an additional entity for N:M relation (e.g. user_badge for N:M relation of user:badge).

### View

![View-flow](https://user-images.githubusercontent.com/70987936/204071899-645ef0f7-f4b3-4f14-851f-5b0da13420e6.jpeg)

Fig 5. View flow

1. Sign up page(`/signup`)
    - Sign up a new user
    - Get `email`, `userName`, `password` as user inputs
2. Login page(`/signin`)
    - Sign in a user
    - Get `email`, `password` as user inputs
3. Main page(`/`)
    - Show a map and make the user select a location and radius.
    - Get `searchBox`, `changeRadius` as user inputs
    - if user clicks `findOut` button, navigate to the AreaFeed page
    - if user clicks `myPage` button, navigate to MyPage
    - if user clicks `report` button, show ReportModal
    - ReportModal: Select degree of weather statuses and add text or photos
    - By clicking `submitButton` in ReportModal, create a report
4. Area Feed page(`/areafeed`)
    - Show weather forecast, weather statistics, and posts of the location&radius selected
    - Get `searchBox` as user input
    - if user clicks `back` button, navigate to the Main page
    - if user clicks `refresh` button, refresh currentWeather, statistics and postList
    - if user clicks a post, navigate to the PostDetail page
    - if user clicks `addPost` button, show PostModal
    - PostModal: Add text or photos and hashtags
    - By clicking `submitButton` in PostModal, create a post
5. Hash Feed page(`/hashfeed/:id`)
    - Show a cluster map with an approximate number of posts with the specific hashtag in each area and show a list of posts with the specific hashtag
    - Get `searchBox` as user input
    - if user clicks `back` button, navigate to the previous page
    - if user clicks `refresh` button, refresh map and postList
    - if user clicks a post, navigate to the PostDetail page
    - if user clicks `addPost` button, show PostModal with the current hashtag automatically filled in
    - PostModal: Add text or photos and hashtags
6. Post Detail page (`/areafeed/:id`)
    - Show the selected post and its replies
    - if user clicks `back` button, navigate to the AreaFeed page
    - if user clicks `addReply` button, show ReplyModal
    - ReplyModal: Add text or photos and hashtags
    - By clicking `submitButton` in ReplyModal, create a reply
7. My Page(`/mypage`)
    - Show posts created by the user
    - if user clicks `seeBadges` button, navigate to MyBadges page
8. Badges Page(`/mypage/badges`)
    - Show badges acquired by the user
    - if user clicks `back` button, navigate to MyPage

### Controller
<img width="400" alt="스크린샷 2022-11-26 오후 1 00 33" src="https://user-images.githubusercontent.com/70987936/204071660-271b8227-5e10-459f-b50a-2dcafa78570b.png">

Fig 6. Controller Architecture

The controller design is shown at Fig 6. Each row represents an API call, with view at left and model at right. Arrow heading model represents http request and user inputs from view. Arrow heading view represents http response from model. API call will be described at design details in specific.

## Design Details

### Backend Design

| Model | API | GET | POST | PUT | DELETE |
| --- | --- | --- | --- | --- | --- |
| User | /user/signup | X | Create new user | X | X |
|  | /user/signin | X | Sign in | X | X |
|  | /user/signout | X | Sign out | X | X |
|  | /user/:id | Get username and main badge | X | Put main badge | X |
|  | /user/:id/badges | Get badge status of user | Post achieved badge | X | X |
|  | /user/:id/radius | Get set user radius | X | Put user radius | X |
|  | /user/:id/achievement | Get achievements of user | X | Put user achievement | X |
|  | /user/:id/post | Get post list of specific user | X | X | X |
|  | /user/:id/report | Get reports created by user | X | X | X |
| Report | /report | Get statistics of specific area | Create new report | X | X |
| Post | /post | Get post list of specific area | Create new post | X | X |
|  | /post/:id | Get context, reply list, hashtag of post | X | X | X |
|  | /post/:id/chain | Get chain of post | X | X | X |
|  | /post/:id/hashfeed | Get reply list, hashtag of post | X | X | X |
| Hashtag | /hashtag | X | Create new hashtag of specific post | X | X |

Table above describes RESTful API design of our service. Besides our API implemented by Django, we plan to use Kakao map API, Weather API, Photo Upload API and Vision ML API. Note that getting reports created by user is still on discussion to implement or not. Also tracking achievement of user will be conducted over every pages, so it will be called either in App or subcomponent. GET of /report and /post will be augmented with query parameters.

### Frontend Design

**Frontend Components**

<img width="658" alt="스크린샷 2022-12-10 15 25 25" src="https://user-images.githubusercontent.com/86710785/206835600-69b38bd9-9943-49fb-8bb3-7d9ef713caf7.png">

Fig 7. Frontend Components

Fig 7. describes the frontend components, subcomponents, and services. The attributes and operations of each are listed in the fields. 


**Frontend Algorithms**

**Components**

1. SignIn
    - onClickSignInButton: If signin is accepted, redirect to the Main page. If not, show details for wrong email/wrong password
    - onClickSignUpButton: Redirect to the SignUp page
2. SignUp
    - onClickSignInButton: Redirect to the SignIn page
    - onClickSignUpButton: If signup is accepted, redirect to the Main page. If not, show details for wrong email/wrong password
3. Main
    - onClickMyPageIcon: Redirect to MyPage
    - onChangeMapRadius: Change the map radius, if closer to left side, minimize, and if closer to right side, maximize from the selected location
    - onSubmitSearchBox(keyword: string): Fetch a location related to the keyword and show it on the map API
    - onClickFindOutButton: Redirect to AreaFeed page
    - onClickReportButton: Show the ReportModal
4. AreaFeed
    - onClickBackButton: Redirect to Main page
    - onClickRefreshButton: Refresh statistics, weather API, and postList with data of the current time
    - onSubmitSearchBox(keyword: string): Send the keyword to the PostList component to filter posts related to the given keyword. If there are 0 posts related, show a blank white list
    - onClickHashtagButton: Redirect to HashFeed Page
    - onSelectOnlyPhotos: Send the option to the PostList component to filter posts that contain photos
5. HashFeed
    - onClickBackButton: Redirect to previous page
    - onClickRefreshButton: Refresh Map and postList with data of the current time
    - onSubmitSearchBox(keyword: string): Send the keyword to the PostList component to filter posts related to the given keyword. If there are 0 posts related, show a blank white list
    - onClickHashtagButton: Load other HashFeed content on current page
    - onSelectOnlyPhotos: Send the option to the PostList component to filter posts that contain photos
6. PostDetail
    - onClickBackButton: Redirect to the AreaFeed page
7. MyPage
    - onClickSeeBadgesButton: Redirect to MyBadges page.
    - onClickLogOutButton: Call signOut() function and redirect to SignIn page
    - onSelectOnlyPhotos: Send the option to the PostList component to filter posts of the selected user that contain photos
8. MyBadges
    - onClickBackButton: Redirect to MyPage page
    - onClickBadge: Show the setAsMainBadge button, and set the clicked badge as selected_badge
    - onClickSetAsMainBadgeButton: set the selected_badge as user’s main badge

**Subcomponents**

1. Post
    - onToggleChainButton: When the chain is closed(button text: Show All), on click the chain of the post is shown, and when the chain is open(button text: Close All), on click the chain of the post is hidden
2. ReportModal
    - onSelectWeatherType: When the user clicks a weather type, set the main weather of the form to the selected weather type.
    - onSelectSunnyDegree: When the user selects a degree, set the degree of sunny of the form to the selected degree
    - onSelectWindDegree: When the user selects a degree, set the degree of wind of the form to the selected degree
    - SelectHappyDegree: When the user selects a degree, set the degree of happy of the form to the selected degree
    - onSelectHumidityDegree: When the user selects a degree, set the degree of humidity of the form to the selected degree
    - onClickAddTextButton: Show the TextboxModal
    - onClickSubmitButton: Submit the form with set attributes and generate a new report by calling the createReport function
3. PostModal / ReplyModal
    - onClickAddPhotoButton: Open and search the user’s local storage for image files
    - onClickSubmitButton: Submit the form with set attributes and generate a new post / reply by calling createPost/createReply functions.
4. NavigationBar
    - onClickHomeButton: Redirect to Main page
    - onClickReportButton: Show the ReportModal
    - onClickMyPageButton: Redirect to the MyPage page
5. PostList
    - onClickAddPostButton/onClickAddReplyButton: Show the Post(Reply)Modal 
6. Map
    - onMoveMarker: Set the selected location to the moved marker’s location
    - onClickMarker: Show custom overlay

**Services**

1. UserService
    - signUp(userName:string, email:string, password:string) → Promise<{status:number, reason:string}> : Call signup POST and return result
    - signIn(email:string, password:string) ⇒ Promise<{status:number, reason:string}> : Call signin POST and return result
    - signOut() : Call signout POST
    - getUserById(id:number) ⇒ Promise<{userName:string, mainBadge:number}> : Call user/:id GET to get information of user
    - setUserMainBadge(id:number) : Call user/:id/mainbadge POST to change main badge
    - getUserLoginStatus(id:number) : Call user/:id/GET to get login status of user
    - getUserBadges() ⇒ Promise<{badges:Badge[]}>: Call user/:id/badges GET to get full badges list of user
    - createUserBadge(id:number) : Call user/:id/badges POST to update achieved badge
    - getUserRadius() ⇒ Promise<{radius:number}> : Call user/:id/radius GET to get user’s radius
    - setUserRadius(radius:number) : Call user/:id/radius PUT to change user’s radius
    - getUserAchievement() ⇒ Promise<{achievement:Achievement}> : Call user/:id/achievement GET to get user’s achievement
    - setUserAchievement(achievement:Achievement) : Call user/:id/achievement PUT to set user’s achievement
    - getUserPosts() ⇒ Promise<{posts:Post[]}> : Call user/:id/post GET to get posts user created
2. ReportService
    - getReport() ⇒ Promise<{report:Report}> : Call report GET to get statistics of the area
    - createReport(report:Report) : Call report POST to create new report
3. PostService
    - getPosts() ⇒ Promise<{post:Post[]}> : Call post GET to get posts of the area
    - createPost(post:Post) : Call post POST to create new post
    - getPostDetail() ⇒ Promise<{post:Post, replies:Post[], hashtags:Hashtag[]}> : Call post/:id GET to get post of the area
    - getPostChain() ⇒ Promise<chain: Post[]}: Call to get the chain of posts
4. HashtagService
    - createHashtag(hashtag:Hashtag) : Call hashtag POST to create new hashtag

**Frontend Relations**

<img width="946" alt="스크린샷 2022-11-26 11 28 25" src="https://user-images.githubusercontent.com/86710785/204069242-54c7541b-1026-4401-8271-8dec115c1930.png">

Fig 8. Frontend Component Relationships

Fig 8. describes the relationships of frontend components.

<img width="953" alt="스크린샷 2022-12-10 15 23 24" src="https://user-images.githubusercontent.com/86710785/206835617-6b6f1406-463c-474e-8633-8fff98c23f69.png">

Fig 9. Frontend - Service Relationships

Fig 9. describes the relationships of frontend components and services.

## Implementation Plan

Fig 10. Implementation Plan   
<img width="672" alt="스크린샷 2022-11-26 오후 12 39 33" src="https://user-images.githubusercontent.com/70987936/204071126-2307498e-6da1-4f44-b812-6e3a78e74077.png">
    

Implementation plan is divided in more specific at table below. We classified difficulty, estimated time for each feature and designated sprint and individual(s). To avoid unexpected situations, we assigned two individuals per feature and main person in charge. (이윤상, 문서윤), (임채은, 김민영) will be the assignment. When development of each component is completed, responsible navigations will also be implemented.

| Components | Feature | Difficulties (1-5) | Time (hour) | Sprint | Individual(s) | Challenge |
| --- | --- | --- | --- | --- | --- | --- |
| Main | Change Radius | 2 | 1 | 2 | 문서윤 | Usage of MUI Slider |
| Map | Render Kakao map API and show clicked area | 3 | 4 | 2 | 문서윤 |  |
| Statistics | Show graphs of reports | 3 | 5 | 2 | 이윤상 | Usage of PieChart and BarChart |
| Main | SearchBox | 5 | 5 | 3 | 문서윤  | Usage of Kakao Map Search API |
| Post | Show context | 2 | 2 | 2 | 임채은  |  |
| PostList | Map all posts and show sorted by time | 1 | 1 | 2 | 임채은  |  |
| Post | Show chain of post | 3 | 4 | 3 | 임채은 | Get entire chain and toggle |
| Modals | Create report, post, reply | 3 | 6 | 3 | 이윤상 | Usage of Photo Upload API |
| Map | Skim statistics when clicked area | 5 | 5 | 3 | 문서윤 | Usage of Kakao Overlay API |
| PostDetail | Show user information and post contexts | 1 | 1 | 3 | 임채은 |  |
| PostDetail | Show all replied posts | 2 | 2 | 3 | 임채은 |  |
| AreaFeed | Show hashtags and SearchBox | 3 | 3 | 3 | 김민영 | Posts should be filtered |
| AreaFeed | Refresh | 1 | 1 | 3 | 김민영 |  |
| AreaFeed | Show current weather forecast | 3 | 2 | 3 | 김민영 | Usage of Weather API |
| SignIn | Sign In | 2 | 1 | 4 | 김민영 |  |
| SignUp | Sign Up | 2 | 2 | 4 | 김민영 |  |
| NavigationBar | Implement Navigation Bar | 3 | 4 | 4 | 임채은 |  |
| HashFeed | Show posts of specific hashtag | 2 | 3 | 4 | 이윤상 |  |
| AreaFeed, HashFeed | Recommend hashtags | 4 | 3 | 4 | 이윤상 | Apply collaborative filtering |
| MyPage | Log Out | 1 | 1 | 4 | 김민영 |  |
| MyPage | Show user information and created posts | 3 | 4 | 4 | 문서윤 |  |
| - | Redux | 5 | 6 | 4 | 문서윤 |  |
| MyBadges | Show all badges status list | 2 | 3 | 5 | 김민영 |  |
| MyBadges | Change Main badge | 1 | 1 | 5 | 임채은 |  |
| AreaFeed | Search hashtag to go to HashFeed | 1 | 1 | 5 | 이윤상 |  |
| HashFeed | Display insightful map of HashFeed | 3 | 3 | 5 | 이윤상 |  |
| - | Keep track of achievements | 4 | 5 | 5 | 문서윤 |  |

**Possible Risks Associated with this Plan**

Although we have already assigned two people to each feature as a safety measure, we have further thought about possible risks. 

The most threatening risks in our plan are to exploit external libraries and developing special algorithms. More specifically:

- Usage of kakao map and chart api
    - We may fail to elaborate external apis to fit our plans. In this case, we will change our design or seek of another libraries.

- Developing unbiasing and recommendation algorithm
    - We may fail come up with an efficient algorithm. In this case, we will try to adopt existing algorithms.


## Testing Plan

### Unit Testing

Every components and modules should be tested. In each sprint, we will test implemented modules by:

- React : React-testing-library, Jest, Enzyme
- Django: Python unit test

We expect the code coverage to be at least 90%.

### Functional Testing

Every API should be tested.

We will use:

- React: React-testing-library, Jest, Enzyme
- Django: Python unit test

We will write mocks. 

In sprint 3, we will cover test RESTful API about Report, Post and Hashtag models. In sprint 4, we will test API about User model.

### Acceptance & Integration Testing

Since Cucumber automatically maps user stories into tests and provides testing without much human effort, we will use Cucumber for acceptance testing. We already wrote user stories by Gherkin in Sprint 1. We will test them in sprint 5.

For integration testing, we will user Travis CI

- Acceptance testing: Cucumber
- Integration testing: Travis CI
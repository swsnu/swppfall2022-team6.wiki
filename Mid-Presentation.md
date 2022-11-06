## Intro(1min)

We will shortly introduce:

- What is NowSee?
    - What needs does NowSee address?
    - How does NowSee satisfy that need?
- Who will use it?
    - Target customers

## Live Demo(4min)

In the mid-presentation, we will demonstrate the following pages, with corresponding features. 

- Main Page:
    - Map
        - Search a location through kakao map api
        - Set a custom area through manipulating marker & radius on the map
        - Display brief overview of the weather statistics of that custom area
    - Report Modal
        - Submit Weather Report of a user’s current location
- Area Feed Page:
    - Weather Forecast
        - View weather forecast of custom area using openweatherapi
    - Statistics
        - View weather statistics calculated from weather reports within custom area
    - Post List
        - View posts tagged with location within custom area
            - Filter posts via search box, hashtags, and only-photos button
            - Refresh the page to load more recent posts
        - Open & close chained posts
    - Post Modal
        - Add a post to custom area, and check that the post is added to the Post List
- Post Detail Page:
    - View the post in detail including its hashtags and replies
    - Add a reply to the post, and check that the reply is chained to the post.

All of the features listed above have been implemented from both frontend & backend aspects. 

## Future Implementation(1min)

We will give a brief overview of our future plans.

- User-related features, such as sign in, sign out and mypage
- Manage badges & achievements of user
- Integrate weather image-classification model for report modal
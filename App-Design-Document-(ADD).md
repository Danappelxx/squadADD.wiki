## Objective

Squad is an app that lets friends coordinate their recurring hang out sessions easier.


## Audience

Squad targets young adults (aging 16-25) of all genders. The target audience is mainly social people or those that have a lot of self-coordinated interests (not club organized). For an average user it would probably be used at least once a week, depending on how much they hang out with their friends.

## Experience

The first time the user opens the app, a login screen will appear. He will 
Start by describing, almost like you are telling a story, how a typical user will interact with your app. Why will they choose to open it, what will they do when it is open, what is the benefit or outcome of using it, and what should they feel when using it?
Next list apps you think have a similar look and feel to what you want for your app. Refer back to them for inspiration on how to make interacting with your app consistent and rewarding.

## Technical

Fill in the first 2 subsections here. We'll return to the others later.
External Services: What APIs or external services will you use when making your app?
Screens: Describe each screen in your app and how you get from one to the other. Are there any screens you could remove from your MVP?

#### External Services

- Facebook login
- Facebook friends
- Facebook messenger api (to solve chicken & egg problem)
- Parse
- Several Cocoapods to make my life easier
   - ParseUI
   - UnderKeyboard
   - ChameleonFramework
   - etc.

#### Screens

- Login screen
   - Login with Facebook
   - Login with username (only in MVP)
   - Embedded signup screen (slides up)
- Group (squad) list screen
   - taken here on successful login
   - button to create group
       - shows list of friends
       - select some friends
       - add name (probably in table header)
       - press 'create squad'
- Group 'item' screen
   - list of members of group
   - red/green light for each member
   - header in table where you can change your status
       - in final product (not mvp), should be a horizontal scroll view slider thing
   - in final product, the creator should be able to add more users and delete some users


#### View/View Controllers/Classes, Data Models

- Data Models (Parse)
    - User 
        - (not modified, after MVP will be Facebook user)
    - Friend
        - user1 (pointer to user)
        - user2 (pointer to user)
        - 2 way relationship (not fromUser/toUser)
    - Group
        - groupName (string)
    - Link
        - fromUser (pointer to user)
        - toGroup (pointer to group)
        - isDown (bool)
- Entities
    - Parse Subclass - Link (fromUser, toGroup, isDown)
    - Parse Subclass - Group (groupName)
- Helpers
    - Parse Helper
    - Style Constants
    - Global Helpers (stuff like UIView extensions)
- Views
    - GroupTableViewCell (cell in group list)
    - UserTableViewCell (cell in user list)
- View Controllers
    - Log In
    - Sign Up
    - Group List
    - User List


## MVP Milestones

#### Week 1

#### Week 2

#### Week 3

#### Week 4

#### Week 5
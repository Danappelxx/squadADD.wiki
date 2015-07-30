## Objective

Squad is an app that lets friends coordinate their recurring hang out sessions easier.

## Audience

Squad targets young adults (aging 16-25) of all genders. The target audience is mainly social people or those that have a lot of self-coordinated interests (not club organized). For an average user it would probably be used at least once a week, depending on how much they hang out with their friends.

## Experience

#### User Experience
The first time the user opens the app, a login screen will appear. The user will either press the sign-up button and create and account, or press the Facebook button and login that way. The user will then be taken to a quick 'slideshow' tutorial, where the main features of the apps are shown. Hopefully the user will pay attention and swipe through them - and will then be taken to their dashboard. The dashboard will have be a (hopefully) fancy table view, with a well-decorated header. The header will contain a 'create group' button, which will take them to a simple screen where they can create a group and invite (Facebook) friends. But, rather than creating a group, say that they were already invited to another group and press on that one instead (in the group list on their dashboard). When they press it, they get taken to the group screen, where they can see a list of the people in the group, and a red or green box next to each user. At the top of the table view, there's a header which has the group name and a swipe-able box that they can swipe to switch their own light from red to green (and vice-versa). Say they change their light to green, because they want to hang out right now. The user then closes their app and does whatever - say opens up Instagram and starts scrolling. After a view minutes, they receive a push notification that states "*user name* in *group name* changed their light to green". This will start a chain reaction, and the user can then go back to the app and see that those that could hang out changed their light to green, while those that couldn't stayed red. Possibly, the light can reset after a set amount of time (say 24 hours) to grey, so then the user has a choice of saying yes OR no, rather than just yes.

#### Inspiration
I'm thinking that the friend invite (and add to group) screen will look something like snapchat's user list, with a checkmark next to each user. Other than that, I'm going to draw some inspiration from YikYak's table view design (since it looks nice, despite being a very basic design).


## Technical

Fill in the first 2 subsections here. We'll return to the others later.
External Services: What APIs or external services will you use when making your app?
Screens: Describe each screen in your app and how you get from one to the other. Are there any screens you could remove from your MVP?

#### External Services

- Twilio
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
        - ~~(not modified, after MVP will be Facebook user)~~
        - fullName
        - lastGroupMentionedInSMS
    - Friend
        - user1 (pointer to user)
        - user2 (pointer to user)
        - 2 way relationship (not fromUser/toUser)
    - Group
        - groupName (string)
    - Group User Relationship
        - fromUser (pointer to user)
        - toGroup (pointer to group)
        - isDown (bool)
- Entities
    - Parse Subclass - Link (fromUser, toGroup, isDown)
    - Parse Subclass - Group (groupName)
    - Parse Group User Relationship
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
*Strikethrough means completed*
#### Week 1
**Start MVP**
- ~~Create Parse Models - 1 day~~
- ~~Add group list - 1 day~~
- ~~Add user list - 1 day~~
- ~~Add ability to change light - 2 days~~

#### Week 2
- ~~Add ability to create groups - 1 day~~
- ~~Add ability to invite people to groups - 1 day~~
- ~~Add ability to invite people and remove people to and from existing groups - 1 day~~
- ~~Add ability to send push notification on light change - 2 days~~

~~**Finish MVP**~~ Done!

#### Week 3
- ~~Add contact list integration - 2 days~~
- ~~Add ability to send invite text messages - 2 days~~
- ~~Add ability to login after invited - 1 day~~

#### Week 4
- ~~Finish ability to send mass-message (solving chicken and the egg problem) - 1 day~~
- ~~Add ability to reply to said mass message with '/yes' or '/no' (and get registered as red or green light) - 2 days~~
- ~~Add ability to reply to push notifications with actions (yes, no)~~
- Create background job that activates every 5 minutes, checking if group user relationships should switch back to false (if they are green to begin with).
- Add option to change 'status switch countdown' in group.

#### Week 5
**Done**

### Raw Totals
**MVP** - 9 days

**Total** - 20 days

### Inflated (read:realistic) Totals
**MVP** - 11 days

**Total** - 24

##Extra Features (if have extra time)
- More polish
     - Pull to refresh animations (like Snapchat, yikyak)
     - Opaque background image
- Simple web landing page (squadapp.io isn't taken :+1:)
- ~~Add admin features (remove users from group, delete group)~~
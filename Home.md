# Acebook Challenge

Below is a record of our processes and learning throughout the 2 week Facebook clone challenge.

## Standups
#### <a name="week1Monday">Week 1, Monday, Morning</a> 
The 2 week project was kick-started with a morning stand-up in which the following goals were decided:

Timetable:

| Time          | Designation   | 
| :-----------: | :------------:| 
| 9:30          | Standup       | 
| 12:00 - 13:30 | Lunch break   |   
| 13:30         | Standup       |    
| 16:45         | Retrospective | 

* Setup a ticketing system on github
* Turn project specifications into actionable user stories and add these to the ticketing system
* Investigate CICD tools and choose one
* Setup the whole project in ruby-on-rails
* Investigate how to run feature and unit tests in rails and what to test for in rails
* Investigate the file structure of a rails project

#### Reflections
Given that the learning goal for this two-week challenge is to learn how to use high-quality processes to build a project in a team, we decided on ruby-on-rails as our tech stack. The documentation for ruby and rails is very prescriptive, meaning less time spent on learning a new technology and allowing us more time to focus on developing high-quality project development processes. Github's inbuilt Cards option provides a convenient way of tracking/assigning project tasks. This was preferred by the team over trello as a neat way of keeping everything project-related in a single repository. Rails was a new technology for the whole team and it was therefore agreed that mobbing a practice project setup would be beneficial. This ensured that everyone is up to speed and in agreement on project file structure, thereby aiding maintainability of the project.

---

#### Week 1, Monday, Afternoon
Once the team felt happy with the basics of setting up a rails project, the following goals were agreed and delegated to 3 pairs:
* Investigate project management options that are available on github
* Write up meeting notes and reflect on team choices 
* Convert project specifications into user stories.

#### Reflections
The aim of the afternoon tasks was to get the project setup steps completed as far as possible, such that the team can make a start on writing the first tests and lines of functional code on Tuesday morning.

---

#### <a name="week1Tuesday">Week 1, Tuesday, Morning</a> 
On the morning of day 2 of our group project, it was agreed to spend the morning mobbing:
* The CI of CICD

#### Reflections
Using continuous integration was prioritised before adding any functional code or tests, to ensure good development workflow (by keeping the master branch clean). The reason we chose to mob was that most of the team had not yet had the opportunity to integrate continuous integration into any past projects and this seemed to be a good opportunity for collaborative growth.

---

#### <a name="week1Tuesday">Week 1, Tuesday, Morning</a> 
With the deadline of presenting our MVP to the client (played by one of the coaches) only two days away, we thought it sensible to:
* Decide on which user stories constitute MVP
* Estimate how long it will take to complete each user story - using the following guide
* Model out the MVC
* Mock the views

#### Reflections
For MVP, the team agreed that we would build a single page app that has 3 routes. The aim being to present a visual representation of the final product to the client. We also agreed that we should try to add some styling - whilst the developer might only be interested in the codebase, the clients might struggle to visualise the final product if they were presented with pages coded without any styling.

#### Retrospective
We initially misused our afternoon standup session - we started mobbing a mock of the views and a model of our MVC instead of assigning and prioritising tasks. Time was wasted researching different api’s as a group, when our time would have been spent more effectively by breaking off into pairs to enact measurable project development.

---

#### <a name="week1Wednesday">Week 1, Wednesday, Morning</a>
The morning stand up involved:
1. Recapping what was achieved the previous day to ensure that everyone was up to speed 
2. Reviewing the items in the to-do column of our project board and picking the days priorities
3. Assigning tickets to team members
We decided to split off into two teams of three, with the aim to:
* Deploy the site with Heroku (the CD of our CD/CD)
* Add MVP functionality to the sign up and (time permitting) the log in page

#### Reflections
It was agreed to prioritise the integration of the CI/CD and we felt optimistic that we achieve this done by the end of the day. The stand up proved beneficial in ensuring that everyone’s understanding of the MVP were mirrored.

---

#### Week 1, Wednesday, Afternoon
The afternoon catch up gave insight into what had been achieved in the morning:
* The sign up and login routes had been set up, with the assumption that the user would only perform successful actions.
* Spent time understanding how routing works in Rails and the 'syntactic sugar' that comes with the framework e.g adding resources to your app routes.rb file generates RESTful routes that come with pre and controller actions.
* We had our app deployed on Heroku which meant that we were on schedule to be able to send our 'client' a link to a live website.
A point that was raised during the morning session was that we need to be mindful about crediting each other’s contributions. This was especially true in our case, where one person would be driving and the other two navigating. Accurately reflecting each team member’s contributions also helped us towards one of the course goals of demonstrating an equal distribution of work. This was achieved by using the 'Co-authored-by:' feature on Github during pairing sessions.

Overall, the morning went well with progress towards an MVP being made by both groups.

The afternoon’s session was shorter than usual due to a careers workshop . As such, we tried to keep our goals achievable:
* Add styling to the sign up and login pages.
* Fix a bug in the Heroku-Travis integration: Travis builds are failing to deploy despite being deployed in Heroku.

#### Reflections
We started modelling the UI before we had finished our stand up but managed to catch ourselves quickly and bring the focus back to planning the rest of the day. After the stand up we continued to model the UI as a team to make sure everyone was happy with how the app was going to be styled. We also thought that it would be best to continue with the CI/CD configuration to make sure that builds were passing as there was good progress with getting the app deployed in the morning.

#### Retrospective
Overall, the team had a productive day. Everything that was set out to be achieved had been completed. Some time was wasted in trying to apply a CSS template that had a tightly coupled HTML template, thereby making it difficult to use. Rather than restructuring the team’s existing HTML file, it was decided that although writing our own CSS will be more time-intensive, that the code-base would look a lot cleaner and would therefore be easier to maintain. Writing our own CSS also gave our team ownership for all the completed work.
What went well:
* Fixed the bug with the CI/CD integration which was great - this turned out to be due to redundant code in our Travis configuration file.
* Added styling to our app that can be easily applied to other areas of the app.
* Made good progress towards an MVP which means we might have time to implement the database functionality to support user authentication before the client meeting.
Key learnings:
* We became aware of the pitfalls of following tutorials and the importance of thinking about what you are trying to achieve and what your code is actually doing.
* Make use of the resources that we have - coaches and other cohort members can help overcome knowledge-hurdles.
* Focus on meeting the minimum requirements.
* Using CSS templates can tie you to a specific way of structuring your HTML and might not always be quicker if you only need to add a minimal amount of styling.

---

#### <a name="week1Thursday">Week 1, Thursday, Morning</a> 
Confirmed we would work on the tickets chosen during Wednesday’s retro:
* Finish styling
* Implement databases
* Progress with the project setup: add a linter, display test coverage and display associated badges on the project README
In this morning’s stand up, we were joined by one of the coaches. Acting as our client, she expressed that she would like to see her username displayed on the landing and posts pages.

#### Reflections
Together with the coach we discussed our development approach and our MVP decisions. We learned that there is a distinction between prototyping and working toward MVP. MVP is a product that you could take to market. Prototype is used to give the client (and developer) a feel for the look and flow of the app. We realised that we were in fact working towards a prototype rather than an MVP. Given that in industry, a team might typically have a couple of weeks to build an MVP and we only had a couple of days (working with a new language), the coach was still happy with our decision and encouraged us to stick to plan. She was particularly pleased with our decision to let the front-end guide the back-end. 

---

#### Week 1, Thursday, Afternoon
This morning went well. The CSS has been refactored for easier scaling. The setup is almost complete - need to allocate a further 30 minutes to tie up loose ends. 

Time plan for the rest of the day: 
* both teams continue with the morning’s exercise and reconvene after 30 minutes. 
* For the rest of the day: implement the C of CRUD so that the client is able to create a new user and create a post. 

#### Reflections
The team working on styling realised the importance of naming html elements appropriately for the sake of scaling. Correctly following CSS’s class and id naming convention makes for easier styling.
The group working on set up needed to constantly ask the creator of the project repository on GitHub to accept third parties apps. 
Implementing the C of CRUD would satisfy the feedback from the coach in achieving an MVP (thus far, we have only created a prototype).

#### Retrospective
Yet another productive day. It was realised that the time taken for project set up is not mirrored in the feeling of accomplishment. That is to say, that the team working on the additional set up of the project did not feel that they had much to show for their work, despite working reasonably effectively (when benchmarked against the other teams, who had yet to integrate the additional project set up). 

The team working on styling enjoyed working with Max’s code, who had spent his own time on Wednesday evening building a basic template for the styling of the landing page. They found it interesting to work on someone else’s code.  It was easy to read and therefore easy to build upon.

Mobbing as a group of 6 is challenging. With so many opinions, it’s easy to get distracted. It’s also important to ensure a steady pace such that everyone has time to understand the current stop before progressing onwards. 

Rails does a really good job setting up the file structure. However, because so much is being done for us by Rails, we are sometimes struggling to understand what’s going on ‘under the hood’. We would like to understand how the three databases we currently have (Test, Development and Production) are set up.

---

#### <a name="week1Friday">Week 1, Friday, Morning</a>
In the morning stand up we concluded that linking the Users database to its corresponding form would be a priority, as well as aiming towards:
* Attaching and displaying username with a post
* Existing users are able to log in
* Raises errors if sign in details are incorrect, redirecting the user to sign up if they do not have an account already
* Styling fixes (correcting background image on homepage, add a log out button)
However, we also believed it to be in our interest not just to implement, but to also understand the database environment.

#### Reflections
The aim of the morning’s tasks was to deepen our understanding of a database’s interaction with rails, travis, and heroku and to successfully link the Users database to the ‘sign in’ html form. 

---

#### Week 1, Friday, Afternoon
During the afternoon we decided to continue to integrate Devise, a built-in Rails authenticator, into our project (specifically linking create an account to the database and linking sessions to the log in function). We chose to mob for the integration of Devise on account of the whole team wanting to understand how it works and based on the assumption that we would work faster with 6 rather than a team of 3. Time-boxing the first hour to monitor our progress and reflect on whether to continue as a team of 6 or whether we would be more effective splitting off into smaller groups. 

#### Reflections
Understanding how rails handles different environments and databases:
* The development environment is on your computer, and is visible when you run rails server. Running rails db in the command line accesses the development database.
* The production database is separate (can be connected to by cloning the appropriate heroku repository). It is handled entirely by heroku.
* The test environment is only interacted with when using RSpec or directly looking into the test database via PSQL. RSpec-helper updates migrations every time RSpec is run, which in turn updates the test environment. 
Overall, the test and production environments are not typically manually altered.

#### Experimenting with Devise:
Devise is a rack-based engine that allows for easier authentication of users.
Resources used to set-up and research Devise: Set-up Guide
Implementing devise took longer than expected, due to a few issues experienced:
* Unable to add devise to existing tables.
* Could recognise existing tables however running migrations threw ‘duplicate name' error.
* Had to remove previously created table and recreate it using devise methods (rails generate devise User).
A main takeaway from this has been to research potential add-ons in advance as it can avoid time-consuming issues later on (such as having to recreate tables and deleting previously generated files).

#### Retrospective
The beginning of the mobbing was successful, however once we entered more unfamiliar territory it became too difficult for everyone to follow along. We have since decided it is a good idea to stop mobbing when the navigators can no longer clearly navigate due to disagreements on how to proceed or confusion with instructions. When this stage is reached we should instead split off to focus our learning. Furthermore, we have emphasised the importance of continuing to share our findings as we have consistently done so throughout our reflections.

We also collectively made our way through a team assessment form, analysing whether we have met the course objectives. When we reconvene, we will correct any requirements not met, including:
* Adding instructions on how to contribute to project in README.
* Adding instructions on how to deploy app in README.
* Adding a link to the wiki in README, citing it as the documentation of our project's journey.
* Discussing and practicing the request / response cycles within our project.

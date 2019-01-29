# Gamification of Student Engagement
## Who are we?
The University of Alberta Students’ Union is the official body that represents all undergraduate students.  We run a wide variety of services and businesses on campus to support students directly and actively work to ensure students have a voice on campus.

The client is Jay Ward, jay.ward@su.ualberta.ca 

## What do we want?
A system to run and track a gamification campaign targeted at getting students more engaged with, and knowledgeable about, the Students Union.

## Why do we want it?
We want to see if/how gamification principles can increase student engagement.  We want to see if we can use these principles to build closer communities on campus, increase awareness and use of our services, and to learn how to better serve our members.

### That’s very vague... specifically what do we want?
A system that enables SU to define challenges that involve (a) going to places at specific times, and (b) answering questions, completing challenges through simple question/answer forms for the purpose of collecting points, reaching levels, and receiving awards.

More specifically, the envisioned deliverables are  
* A mobile first web interface for end users
    * We want to target people using their phones to make it easy and convenient to use the application.
    * A web app that is designed with a mobile experience first is easier to maintain, works cross platform, and uses technologies that are more broadly applicable than a native android or ios app.

* Accounts limited to U of A students (oauth using the @ualberta.ca domain will do)
    * It’s a bureaucratic pain in the ass to get IST to let you use their single sign on platform.  It’s additional layers of bureaucracy to pull out the ‘is a student’ flag.  I’d rather you spend your time coding than waiting on approval for a key element.
    * Using Googles oauth system will give you the same functionality but in an open format that you don’t have to ask permission to use.
    * Oauth is widely used and will make it easier to trial the system other places.

* Reward structure & prize management
    * Figuring out how many reward points each task has, what to call them, and how to represent progress all the key gamey parts of gamification. 
    * The system here also sounds like a lot of fun to try to figure out and you all are probably as familiar as I am with the psychology behind this stuff, so go nuts.
    * I have the ability to provide tangible prizes for usage of this app if/when we deploy it.  At what point does someone get a free coffee or an SU t-shirt or a slurpy?  Is it level based?  Can you cash out points?  This kind of thing needs to be figured out.

* Point/XP transaction log
    * It’s very important when dealing with credits/debits of any sort to use a transaction log instead of a single field in a database.  This lets you investigate the system and know when, why, and how changes were made.
    * Since the system will eventually end up being used to trade points for cash value goods, having an audit trail is essential.

* Tasks/modules that earn you points/xp/rewards
    * Survey completion (google forms integration would be good here)
        * The in house research team would love another avenue for pestering students about things.
    * Event attendance (mobile geolocation between specific time frames)
        * We want a way to inform people about SU specific events that are going on that they might not otherwise know about.  Like the farmers market in SUB on Thursday.
        * We want to encourage people to at least show up.  Inertia is a real thing mentally and socially.  A little extra push is all that is needed some times.
    * Simple quiz (rewards based on right answers)
        * Unlike surveys, quizes have a reward structure for being right.  That encourages learning about the topic being quized on and one of the prime motivators for this app is to get people to learn about the SU.
    * Logging into the app
        * Providing a small daily reward for opening the app provides an incentive to keep checking the app and making it sticky in their heads.
        * Allows us to more confidently roll out tasks over time instead of front loading the app with all the things and overwhelming the user.
    * Recruiting a friend into the app
        * BWahaahahahaha!  More users means more engagement means more goodness!
        * Figuring out a way to scale the reward based on the usage of their referrals would be great so people don’t just sign up and never use it.

* Stat tracking & reports so we can see how well the system is doing
    * Obviously we’re going to want to know how many people are using it, what the spread is, and which systems are working well.
    * Reporting is hard to generalize.  I don’t have specifics here because they will depend a lot on how the system materializes.

* Secure API
    * Push notifications when someone claims a prize
    * Authorized systems able to poll someones point balance/claimed prizes
    * Authorized systems able to add a transaction log entry
    * This is a standard  API loop requirement.
        * If a free coffee is on offer, it should push that notification to an external system that can actually provide the prize.
        * The system should be able to audit the log to make sure it’s a valid request.
        * If a free coffee is actually claimed, the external system should report that back to this system.
        * This also lets us interface with other services like giving out points to volunteers.

# How do we want you to make it?

## Required Technologies
These are the core technologies that most of the SU web projects are built around.  Our staff have experience and expertise in their use.
* Django 2.x running on Linux with a MySQL/MariaDB backend
* Django REST framework

## Suggested Technologies
This is a much more flexible list.  We use these frameworks and packages often but not in every project.  Often there are multiple options and we’ve evaluated them and put a stake in the ground saying ‘This is the one we will use!’  It makes it easier to maintain and support when we have less broad frameworks to learn about.  
* Bootstrap 4
* Vue.js

# Why should you?
* It helps the student community. 
* Your point of contact is a developer who works on campus and is available to answer questions.
* A good end product will see production and active use.
* The technologies used are widely used in industry and will provide good resume talking points.
* We provide references!

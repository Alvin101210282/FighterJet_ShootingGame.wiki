## 1.  Executive Summary
This report contains the steps on addressing the project vision in order to fulfill requirements of the stakeholders. The product the team will be working on is a game called Jet Fighter Shooting game.  This game involve player controlling a plane on their side, trying to shoot down enemy plane on the other side. With this idea in mind, the current product lacks attractiveness and improvement must be made. In this development process, the DAD framework is followed as being used as guidelines. In the case of this report, the team begins with the first phase which is the inception phase. 

Throughout the inception phase, few aspects that were identified and covered on, as there are identifying the vision for the project, bringing stakeholders to agreement around the vision, identifying the initial requirements, technical strategy and project plan, setting up work environment, having to form initial team, and finally identifying the possibly risks.   

## 2.  Problem: The business problem that is being addressed and the value to your organization of doing so. 
 The team realize that the game lacks innovation and requires new ideas to be implemented into the game. Current product has similarity like the existing market products or may even lack features to be a complete game. The current game has no clear objective as it is very basic. Furthermore, the game has various bugs at the initial stage already such as the enemy plane are not appearing consistently on the UI display and the speed on the player’s plane is not regulated on a certain extent. The game generally lacks value to entertainment users.  Therefore, with the agreement from the product owner, the team intends to add on additional features to increase the uniqueness of the game in order to provide new challenges to enhance the gaming experience.  

## 3.  Initial architecture: High-level technical architecture being followed, and, if appropriate, any alternatives considered and why they weren’t chosen.
The team consider following the MVC architecture model for the project development process. The framework consists of three components which are Model, View and Controller. Each of these components are assigned specifically to handle the development aspects of an application.  
<img src="https://github.com/Alvin101210282/FighterJet_ShootingGame/blob/master/model-view-controller-light-blue.png" alt="MVC architecture" width="500" height="500"/>

**Model:** This component carries out transferring of data either between the View or the Controller components.  

**View:** Representation for the UI logic of the application, as the final users were to interact with it. 

**Controller:** Acts as an interface between Model and View components to process various of business logic, and the manipulate data using the Model component and interact with the View component to render the final version of output. 

Regarding the alternatives that is considered by the team, the team was aware of different software to use for the development process as this may be an issue if not considered appropriate. Therefore, the team final decision is to used Microsoft Visual Studio, instead of Xamarin, NetBeans and others because of the familiarity among all the team members. The programming language used by the team is C#, as it is the language most convenient to be used by the team.
    


## 4.  Scope/initial requirements: A summary of the scope, potentially including a list of the major stakeholder goals to be addressed. A scope overview diagram is often useful, such as a use case diagram or a business process diagram.

The scope for this development is mainly to develop and improve the game product which focuses on achieving the goals of stakeholders. The current game seeks for improvement, and therefore our team’s target is to upgrade the game into something generally completer and more playable. For the initial requirements, the team are to use goals driven strategy as it will provide the team with great flexibility on how we can decide and approach on a solution. Basically, the goals in this strategy can be captured into a list and be made available for members of the team involved in the project. Goals here are mainly referred to the goals of the stakeholders in what is there to achieve through the product. 

**Goals of the stakeholders:**

* To improve the current product into something with higher market value. 

* To increase the attractiveness of the game product to customers which could boost the exposure of the product in the market.  

* To create a unique product which differs from existing product of today.  

* To make the game more challenging with various objective intended to be added into the game. 

* To provide a fulfilling experience for the users and customers with the aesthetics design of the game.  

![Use case diagram](https://github.com/Alvin101210282/FighterJet_ShootingGame/blob/master/Distinction_Task_1.png)

## 5.  Release plan:The project schedule showing number of iterations, their durations, and expected release dates. May use a high-level Gantt chart.

## 6.  Risks:A list of the critical project risks, mitigation strategies, and contingency plans.
Critical project risks must be assessed before the development period as to reduce losses and to predict shortcomings that may occur in the future. The team were to make a list of risks, including the mitigation strategy.  

| No.  | Critical Project risks | Mitigation strategies | Contingency plans  |
| :---         |     :---:      |     :---:      |          ---: |
| 1.   | The team may face program bugs that are hard to solve, which may affect the final product.     | Plan out the implementation of codes to analyse the feasibility for the product.     |Plan the implementation of the codes in detail in the case to possibly avoid heavy workload of debugging, if manageable within allocated time.               |
| 2.      | Allocated time for the product development or improvement may not be sufficient        | The team must plan the development process in detail in order to have a strict schedule to be able to the meet deadlines. As the tasks will be divided equally for each member of the team, the team should set deadlines for each task, set as goals.       | Categorize the task into different priorities as to which may support the ideal final product. This may help to cope with contingencies and not jeopardize the product in case of shortcomings.               |
| 3.     | Team members might not be free altogether at the same time to cope with the workload which may slow down development progress.  |Encourage to have frequent meeting such as scrum meeting, as to report on progress and to discuss about each of team members time management.  |Assign tasks efficiently as in to understand each other’s strength and weaknesses, to push for the best progress rate with the time given.  |

## 7.  Assumptions:A list of key assumptions and decisions (if applicable).
* The team will use the C# to program the product throughout the entire development process as the team should have the proficiency in the programming language.

* It is assumed that the team will have enough knowledge to implement the features for the product.

* The team will understand the product goals to be achieved

* The team should have enough resources in order to carry out this development process such as having a laptop and WIFI access.

* The team will have the right set of attitudes to carry out the responsibilities.

## 8.  Software development process:An indication of the process being followed (if applicable).
The team decided to follow the disciplined agile delivery (DAD) software development process. DAD is a closer approach to agile solution delivery. 
 
 Supports a set of roles which is primary and supporting roles. Primary roles are stakeholder, team member, team leader, product owner and architecture owner. Supporting roles are specialist, domain expert or subject matter expert, technical expert, independent tester and integrator. In comparison with Scrum, DAD involved with ten roles as the focus of DAD is on the all aspects of solution delivery and full delivery lifecycle.  
 
 In DAD each team member will have one or more roles and member will switch their role over the time. Some role can have zero or more people performing it within sometime.  Roles do not equal to positions. DAD is a hyrbrid approach which extends from Scrum with includes the Extreme Programming (XP), Agile Modeling(AM), Unified Process (UP), Kanban, Software Development, Lean, SAFe, LeSS etc.  
 
Disciplined Agile Delivery (DAD) consist of four life cycle of development: 
 
1) Agile Delivery Lifecycle was extended from Scrum. 
 
2) Lean Lifecycle is an advanced concept which laid on top of Scrum which requires discipline and self-awareness. Lean lifecycles focus on minimizing work in process, maximizing flow, a continuous stream of work, and reducing bottlenecks. 
 
3) Continuous Lean and Agile Delivery Lifecycles:  
The focus of this lifecycle is mainly on construction and transition stage as the teams is required to be familiar with continuous integration and continuous deployment and other Disciplined DevOps strategies. Continuous lean and agile delivery lifecycles involve with the stages of product is shipped into production or the marketplace on a very regular basis. 
 
 
4) Exploratory (Lean Startup) Lifecycle: 
Based on the feedback from the stakeholders, the team must provide a new and testable solutions.  The team will require to explore the existing needs on the market. Exploratory lifecycle can be a replacement for the Inception phase of other DAD lifecycles to be used continuously or validate the vision throughout the lifecycle. 
 
Disciplined Agile Delivery (DAD) goals for three stages: 
1) Inception (Ensure the team is on the same goal) 
* Form Team 
* Align with Enterprise Direction 
* Develop Common Project Vision 
* Explore Scope 
* Identify Architecture Strategy 
* Plan the Release 
* Develop Test Strategy 
* Develop Common Vision 
* Secure Funding 
 
2) Construction (Building a consumable solution gradually) 
* Prove Architecture Early 
* Address Changing Stakeholder Needs 
* Produce Potentially Consumable Solution 
* Improve Quality 
* Accelerate Value Delivery 
 
3) Transition (Release the solution into the production) 
* Ensure Production Readiness 
* Deploy the Solution 
 
Disciplined Agile Delivery is most suitable for small or medium sized projects. However, projects of all sizes can made through DAD method. 

## 9.Other project details (where applicable): 
### a.  team makeup (resourcing plan)
The team consists of three members which will be involve in the development process of the product. The basic roles are stated as below: 

* Jibril (Team Leader) 

* Kuan Hao (Deputy Team Leader) 

* Alan (Member) 

However, team members will have cross-functional roles.  

### b.   communication plans
The team will use various communication platforms in order to keep in touch, to report to each other and most importantly to plan the development process. The list below will display the communications tools being used: 

* Discord – Used to have meetings or discussion regarding the development. Files can be shared through the platform too, such as references, images, zip files and many others.  

* WhatsApp – mainly used to communicate when on the move or need confirmation as soon as possible. Besides that, this may be used for single communication and an alternative for sending files in case of any issues faced with discord.  

* Email – may use email for formal invitation to application and to send documents that may vary in sizes.  

### c.  escalation procedures, and
In case of emergency, the team will have a meeting in order to brainstorm solutions and ideas to try and solve the problem that is affecting the progress or the product value. 

### d.   governance strategy.
In the situation where the team are unable to solve the issues being faced, especially when it is an emergency case, the team can possibly resort to consulting with the supervisor.  

### Week #13 Reflection
Finishing up the capstone project, spent time working on the final Presentations and getting things in order for that. We also sent traffic up to the ELK Stack since the last reflection and were viewing the data in there. Once the data was there we made some visualizations to help view all the data at a glance. Overall, although things didn't really go according to plan for much of the project, I feel like a lot of learning was accomplished and hopefully I'll be able to use this experience in my post-grad position.
***
### Week #12 Reflection
Spent time working with the implemented NetFlow collector to see if that works better than the Softflowd program that we've been having trouble with. It seems like it can gather more than the the previous program. We have seen online that it also has issues when it comes to dropping random packets, not picking up on large chunks of traffic, or just simply stopping working altogether. But we haven't run into any of that so far when working with it. Just need to send the traffic to the ELK stack and view the data there. 
***
### Week #11 Reflection
TODO
***
### Week #10 Reflection
After hooking it up to a new subnet, there wasn't any other real progress on the troubleshooting. Issue probably stems from the Softflowd program that we are using. Next step to fix will be to utilize a different program on the Ubiquiti router, it has a NetFlow module implemented by default that we will look to explore.
***
### Week #9 Reflection (3/27/2022)
Made progress on the Pi configuration this week, until the SD card that I was using within the Pi stopped working. Not sure why but had to redo that progress and that took up most of the time. As of now, it doesn't seem like just utilizing a Pi will make the malicious activity show up so we plan to hook it up to a new subnet to see if that troubleshoots the issue.

Our hope for the end of the sprint is that we can have the malicious logs populating and then can focus on creating the alerts for the final few weeks.
***
### Week #8 Reflection (3/13/2022)
This week went okay, we discussed possible solutions to the issue we had in the last sprint. The solution regarding the Raspberry Pi appeared to work, however we are still having some issues with it not being reliable. Now it is believed that this may be an issue with Softflowd specifically and doesn't have to do entirely with the VM's/Router. Moving forward, we're going to mess around with the Pi and the router configuration to see if we can find a better solution. 
*** 
### Week #7 Reflection (3/6/2022)
Definitely the worst week for our project, we ran into a lot of hiccups when trying to get the logs up to the ELK Stack. This was the main focus in our video as it caused us a lot of issues. We spent the first weeks looking into the attacks and doing them, which meant we left the last week for the ELK Analysis. This was because we didn't think it would cause issues. 

Overall, all the attacks that we did worked, which is good. But we still have the overarching issue that we need to solve. Moving forward, we scheduled a meeting for this upcoming week where we can hopefully discuss our options and figure out where to go from here. 
***
### Week #6 Reflection (2/27/2022)
Continued work on testing the attacks, this weeks focus was on the DoS attacks. Everything is going pretty smoothly, the attacks are getting picked up by NetFlow so far. We have to take some time to look through the logs and figure out a way that we could alert on them which may be tricky. Hopefully we have enough time to dive into the MiTM attacks this upcoming week and there are no complications.
***
### Week #5 Reflection (2/14/2022)
Getting into sprint two was pretty straightforward so far. We went about looking into SSH attempts and how NetFlow react to them through our ELK Stack. The information there should allow us to create alerts fairly easy, (as hoped for in sprint one). I'm hoping that next week, when we go about working on the DoS attack that it goes just as smoothly as this week. 

As I find each week working on this, it's becoming much easier for me to navigate through Kibana. Maybe part of our research in the future can revolve around implementing some different dashboards/visualizations if time permits. 
***
### Week #4 Reflection (2/13/2022)
Finishing up the first sprint of the four was pretty easy and went as planned. Most of the work this week was just about bringing all our research together into the report and configuring the server. No real issues in this week, moving forward into the next sprint should go as planned. Hopefully all the research we've done in these past few weeks translate well into real world execution. 

***
### Week #3 Reflection (2/6/2022)
Last week was all pretty straightforward researched based work, this week we translated that work into hands on work with our environment. We found some tools that will let us run a DoS attack against the network and made progress in understanding and utilizing MiTM attacks on the network. Overall, I think that the hardest piece for this week was definitely thinking about the ways to actually accomplish a MiTM attack as neither of us have any experience with it. This will most likely be the hardest milestone going forward.

For next week, we plan on going through and having a solid Sprint Report meeting. Other than that most of the work entails moving forward into a new Sprint, in which we will actually leverage these attacks against our network, (or at least attempt to).

***
### Week #2 Reflection (1/30/2022)
This week, most of my time was spent researching attacks and updating the [documentation page](https://github.com/wAlber47/NetFlow-CNCS-Capstone/wiki/Documentation-for-Sprint-%231) with important relating to these attacks. Although we've already spent tons of time in classes learning about the attacks, it was interesting to look at them through the lens of NetFlow. Thinking about the data that is generated with the attacks and how a service can utilize that data was really thought-provoking and is definitely a skill that can be taken into the real world. 

Due to the hands off nature of this weeks work, (research), I didn't run into any big issues.

In the next week of Capstone work, our goal is to utilize this research to configure our server to be vulnerable to the attacks so that later on down the line we can leverage them against the network. DoS and SSH Compromises seem fairly simple to implement, however the MiTM attack may require a little more thought to implement.
***

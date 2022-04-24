### Week 12 Reflection
We took a turn and starting looking at the implemented NetFlow collector instead of using the Softflowd program that we have been using thus far. This was because of the continuous issues we were running into with it. In the research we conducted there seems to also be some problems with this program as well, perhaps due to it be outdated. However, we have not run into those problems ourselves. Next we just need to be able to view the traffic in the ELK stack.

### Week 10 Reflection

This week involved more hardships with the generation of the flows in the ELK stack. We created a simple network environment in packet tracer in the hopes of generating that flows necessary for creating alerts and graphics. We hope to meet with Adam and possibly option alternate solutions that we have not explored yet. If so will go about pursuing those, however, we may have to commit to the packet tracer route. This may include us trying to export the logs and send those to the ELK stack or just doing the visualizations and pattern recognition in packet tracer.

### Week 9 Reflection 

We went through the solution that Adam suggested with the Pi and ran into some trouble with it. We hoped that this would help us to get the logs to populate. Right now it doesn't seem like that will work so our next plan of action is to put the vulnerable server on a different subnet so the logs have to travel through the router that NetFlow is running on and hopefully they will show up. 

### Week 8 Reflection

This week with met with Adam regarding some issues we were having while attempting to capture the malicious packet sessions. After meeting with Adam we had a few ideas to try. We believe now that they may be something up with softflowd itself that may be causing a problem. Our next steps are to try different solution and find what will work best for the purposes of our project.

### Week 7 Reflection

This week we focused on trying to do the analysis of the logs in the ELK Stack, however we ran into some issues. We covered this in our video, but I will explain it here as well. The logs for the DoS attack we not showing up at all. We noticed that in addition we could only see the logs of the packet coming from the kali box nothing coming back to it. Even though the DoSing session would close, it was not visible. We took out the switch because we believe it was going through the router with NetFlow on it. We then did some research and came up with a few ideas as to work arounds or solutions. We hope that this upcoming meeting we have with you will help us decide the best solution.

### Week 6 Reflection

This week was dedicated to starting the attacks on the vulnerable web server and viewing them on NetFlow. We successfully got the attack to be picked up by NetFlow and we will have to take more time to analyze the packets and the alerts to find the best way to be notified that a DoS attack is in progress.  We will look to continue on with this attack and will possibly move on to other attacks like the MiTM attack if time permits and the alerts are finished with regards to the DoS attack.

### Week 5 Reflection: 

This week was all about preparing ourselves for the tests that we are going to do on the vulnerable web server. We looked into SSH and how they would show up in NetFlow and in our ELK stack. We believe that with this information and the help of the ELK stack we will be able to create alerts. Hopefully next week we will get into actually simulating the attacks. We haven't really given a ton more thought on the men in the middle attacks. For now I believe we're just going to focus on SSH and the DoS attacks. He also talked about the idea of creating multiple visualizations in Kibana.

### Week 4 Reflection: 

This week was all about tying up loose ends. We needed to translate all of our research into GitHub and finalize our Sprint Report. We spent some time discussing the attacks that we originally chose to leverage against our vulnerable web server. We learned that since we don't have Wi-Fi capabilities within our network it would be hard to simulate a realistic man-in-the-middle attack. So the man-in-the-middle attacks would simulate if someone were to already have physical access to the environment. Other than that we are preparing ourselves and making sure we are ready to leverage those attacks against the web server in the next Sprint. In addition, we need to spend time getting to know how the DDoS simulator works and how it appears in NetFlow.

### Week 3 Reflection:

This week, similarly to last week involved a lot of research on my part. I spent a significant amount of time trying to find DoS simulators that we could use against our webserver. There were many options out there however a lot of them cost money or the wouldn't work with our environment for one reason or another. But I didn't eventually find one that I believe will work with our environment and it is also free and open source. Will was working on trying to find out how we can also simulate MiTM attacks. Next week will be about attempting implementation and working out kinks. Depending on the success of the implementation we may be able to start conducting the attacks and become familiar with how the appear the ELK stack.

### Week 2 Reflection:

This week Will and I took the time to research different attacks and tried find out which ones we could reasonably get to be detected by NetFlow. In the beginning we had these grand plans of being able to detect and prevent all sorts of attacks. However, we decided that it would be best for us to just look at one attack for now and then move to another if time allows. We decided to go with the DDoS attack. We believe it would be relatively east to set up the rules, we will likely have to do some trial and error with detecting how many packets come from the same IP within a certain amount of time. Initially we were having trouble with finding helpful resources, we want to stick to our original plan and make sure we are almost solely using NetFlow. However, it seems like we will need an add-on to the ELK Stack to achieve the desired outcome. As far as skills are concerned, we have strengthened our research skills in addition to know where to find credible information. For next week, we will likely start the implementation process and start to create rules to detect DDoS attacks.
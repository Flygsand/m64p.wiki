Quality of Service (QoS) is a way for routers to prioritize certain traffic. Traffic like voice and online gaming can be prioritized so that in times of network congestion, real time traffic is sent first.

On Linux, m64p automatically tags netplay packets with "EF" (Expedited Forwarding), so there is nothing additional that needs to be done.

The following guide will show you how to enable QoS for m64p netplay on Windows:

### 1. Open "Edit Group Policy"

![](https://user-images.githubusercontent.com/848146/96302400-fcd13b80-0fb5-11eb-9e31-db72f0a8507c.png)

### 2. Right click on "Policy Based QoS" under "Computer Configuration". Choose "Create new policy"

![](https://user-images.githubusercontent.com/848146/96302614-58032e00-0fb6-11eb-84e6-807181605a92.png)

### 3. Name the policy "m64p" and set DSCP to 46 (Expedited Forwarding). Click Next

![](https://user-images.githubusercontent.com/848146/96302790-97317f00-0fb6-11eb-878f-1a82dd3e5d3a.png)

### 4. Select "Only applications with this executable name" and enter "mupen64plus-gui.exe". Click Next

![](https://user-images.githubusercontent.com/848146/96302976-e37cbf00-0fb6-11eb-9554-4641602676f0.png)

### 5. Leave "Any source IP address" and "Any destination IP address" selected and click Next

![](https://user-images.githubusercontent.com/848146/96303132-263e9700-0fb7-11eb-98a9-ae7e5332a57e.png)

### 6. Change the protocol to UDP. Click Finish. Your policy will be created

![](https://user-images.githubusercontent.com/848146/96303179-38b8d080-0fb7-11eb-8a9e-b13a64668f26.png)

### 7. Open the Command Prompt as an Administrator

![](https://user-images.githubusercontent.com/848146/96303302-69990580-0fb7-11eb-8c0c-bae8b6e9e84b.png)

### 8. Enter the command "gpupdate.exe /force" and hit Enter. This will update the Group Policy

![](https://user-images.githubusercontent.com/848146/96303349-7a497b80-0fb7-11eb-973d-9402aeef055b.png)

### 9. All done! m64p netplay packets will now be prioritized by your router if it supports QoS
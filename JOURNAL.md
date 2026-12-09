<img width="1917" height="1006" alt="Screenshot 2026-12-02 114053" src="https://github.com/user-attachments/assets/28dd1ca8-6792-4c8e-8d24-4dc123799655" />---
title: "Clean O Bot"
author: "Klinsman Tiong"
description: "A vacuum cleaner robot that can track it's movement to make sure every space is covered and not to go back to places already covered"
date: "September 1st"
---

Hello! This is my first time creating a hardware project or robotics project and am very excited about it. I started this project because i was just introduced this Hackclub from my new pre-university classmate so i wanted to start a project before i turn 19 next year. Then i thought about my house back in Sabah is quite big so it would be kind of tiring to sweep so i wanted to help my family back in sabah so i thought about a vacuum robot and therefore the project i am going to make is a vacuum cleaner robot. Although i don't have past experience on robotics project i am quite confident on my software skills so i will be coding the software myself and creating the PCB(although its also my first time doing this) on its version 2 and other functions like mapping the room and more. 

I have done research on cleaning bot from references Google, Claude AI ( for its hardware as i am new to electronics), CesNieto DIY vacuum bot, Youtube( on how vacuum works, how blower motor creates the vacuum and designs of cleaner bot).



# September 2nd to September 7th: Researching and studying


Thought that i only had to write journal then i can start but after asking questions in forge_help, a friend and claude AI, found out that I need a wiring diagram,
a proper 3d printable model with every measurement accurate. Cause i originally wanted to get the products first and then test out the hardware to learn along the way but i was so wrong it turns out we got to plan everything first which i agree as it is more budget friendly and systematic. I also made the mistake thinking that i only had to send a summary of what i wanted to do with a list of materials.

So i started to search for materials for it then came across a DIY vacuum robot website made by CesNieto and learned what actual system and how everything should look like and researched all the fundamentals like what each modules does, what a breadboard is and most of the basics. I only start my journaling week by week because i didn't know that we had to journal nearly everyday 
<img width="1517" height="897" alt="image" src="https://github.com/user-attachments/assets/2316830d-383a-45cf-9f2d-ad5ed6c0b01c" />




**Total time spent: 35 hours totaling up that week**



# September 7th to September 14th: Deeper Research and wiring diagram

Studied more deeper into the vacuum robot and it did not seem as simple as it looked. Learned how a vacuum works and that i need a 12V blower motor for it to work which i used the same as CesNieto.
This is an image i generated using Claude to understand more clearly
<img width="880" height="411" alt="image" src="https://github.com/user-attachments/assets/a6bdf2ca-1f4b-4681-9fcb-b9b96630eea4" />

Then i used the Delta BFB1012EH blower motor rather than AVC BA10033B12G because i couldn't find other shops to buy other than Amazon but for some reason Amazon doesn't deliver to my country so i will be using this alternative as it is more common

<img width="1212" height="537" alt="image" src="https://github.com/user-attachments/assets/23eee542-986f-45f0-a3fa-183e8efc4ecb" />

I needed a battery that is rechargeable yet needs to be 12 V so i found this LiPo battery but found out LiPo battery are too unstable to use and need a specialized balanced charger to charge.

<img width="1510" height="717" alt="image" src="https://github.com/user-attachments/assets/2f5d8317-3e70-4f97-bbcd-a0e22159121d" />

Found alternative battery called LiFePo4 battery that is rechargeable, stable, easy to charge and has 12 voltage although it does have higher cost.

<img width="952" height="472" alt="image" src="https://github.com/user-attachments/assets/c393a42c-bf60-4df9-b281-9de6cfcd4ff4" />


Started to design the 3d CAD model and tried to use TinkerCAD but was a utter failure as it is completely not detailed enough and aren't accurate. Also discovered KiCAD to design my wiring diagram.
<img width="1912" height="905" alt="image" src="https://github.com/user-attachments/assets/67aa64ad-d709-4794-a4aa-f440856e7b57" />
So then i found FreeCAD and tried experimenting a bit but completely do not know how to use it so i watched maybe 3 youtube videos to learn how to use it and realized this is going to take a long time and decide to put this as the last task before submitting my project for review.




**Total time spent: 30 hours**



# September 14th to September 19th: Finish designing wiring diagram and learned more about forge requirements


Continued to design my wiring diagram and realized that for some electronic parts i need to design it's symbol myself using connectors a<img width="1226" height="851" alt="image" src="https://github.com/user-attachments/assets/8ba38924-8d79-4c12-aad3-1409bc658ef3" />
nd took me some time because i was finding out where do all these wires and pins connect. Studied more about Esp32 S3 and researched on what microcontrollers does, how does it communicate and where does the pin go and which pin to use.
<img width="977" height="546" alt="image" src="https://github.com/user-attachments/assets/c22c6e2b-f3fa-4cf4-9193-8df806b13243" />

Then found out that I need a BOM file to record my list of materials and that the list of materials is not suppose to be in my Journal. Which my journal is suppose to record my progress and that my README is like a table of contents where my file should not be in there but my screenshots while my files should be in my main.

<img width="1226" height="851" alt="image" src="https://github.com/user-attachments/assets/078c850f-fa2f-40fa-89b3-2cccff9a0434" />
<img width="1912" height="845" alt="image" src="https://github.com/user-attachments/assets/59fc4951-e829-40d7-bc30-63e466129323" />


**Total time spent: 12 hours**

# September 24th: changing battery type and working on BOM

Listing out the BOM made some changes which is my battery changing it from LiFEPO4 battery to a Lithium ion battery because my country does not allow LiFePO4 battery to be shipped here so i have no choice but this is also a good alternative just that it is slightly less stable than LiFePO4 battery since the quality decreases when overcharged 
<img width="1512" height="862" alt="image" src="https://github.com/user-attachments/assets/7a2d6fdf-cb3d-4103-9538-923a7efb8326" />

i still have some materials i haven't finish listing due to the reason that i can't find my ideal materials ;-;


**Total time spent: 1 hour**

# September 26th: Change some things in BOM almost finished

Almost finish the BOM only left the little things but changed the brush motor again cause i am not sure if it has enough torque as well as wheel size cause i previously tried 32mm but it ended up being too short so i changed the wheel to a 42mm*19mm sized wheel. Then for the brush motor i changed it from 10:1 n20 motor with 1000rpm and 16 torque to a motor with 1350 rpm and 175 torque that can handle the friction between floor and the silicone roller brush
<img width="1460" height="705" alt="image" src="https://github.com/user-attachments/assets/ebeacfb2-fd36-4538-b10e-bc09a2394595" />

**Total time spent:3 hour**

# October 9th: Finished BOM 

Finally finished this i had to change the encoder motor because it was way too expensive from pololu and found a much cheaper alternative though the shipping fee is still pricy from DFRobotics which has similar motor though slightly weaker. Then realized i have to actually add links to my products from looking at one of the comments in forge-help so had to change up some things there then i used AI to redesign the BOM to make it more proper for people to see instead of just a white sheet with lines. Also learned about protecting electronic parts with Inline fuse, heat shrinks and heat sinks also on how to protect chassis with heat inserts so that the screw doesn't damage the chassis.

I also found out that i can't use the spreadsheet file in github so my cool design can't be used ;-; and have to use the csv file instead not complaining though. Annndd i did checkout the ducktop guy and referenced his README and took the idea of adding the board thing so i learned about it added it into my README as well man that guy is cool.

<img width="1347" height="437" alt="image" src="https://github.com/user-attachments/assets/82297517-68d2-4be8-b79e-eb975a4ce3e8" />

<img width="1917" height="747" alt="image" src="https://github.com/user-attachments/assets/65c264cf-7628-4ec2-a86b-71e550e2eeaf" />

<img width="1917" height="727" alt="image" src="https://github.com/user-attachments/assets/7eed3302-ff6e-4f87-ad55-7cda6edda5cb" />

**Total time spent:5 hour**

# November 4th: Started coding

I had to stop for a while due to exam and sickness but i am back on my project and have started coding and initialising the git it took some time because the setting up had error since i used vscode and did not know how to connect the hackatime to it, downloading Git and using it though i still am not sure what Git does only know that it connects to Github and is a way to help Github collect data to there. Had some trouble with PlatformIO because the version i downloaded wasn't the earliest so i could not use the espressif library so i had to go to windows powershell and upload New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force this code cause windowns did not want to read the file from espressif library if it was too long and using this will like kind of force window to read or download it and coded it to light up led.

<img width="1465" height="617" alt="image" src="https://github.com/user-attachments/assets/07aab371-464d-4cd1-ad2f-6151c785fac9" />

**Total time spent:3 hour**

# November 5th: Started Cad and continued coding

I never done CAD before so i watched a youtube video here is the link [![how to use Solidworks](https://img.youtube.com/vi/jhaPTx056vI/0.jpg)](https://www.youtube.com/watch?v=jhaPTx056vI&t=566s) 

then created CAD folder inside my ProjectCleanBot folder to put all my designed model in as well as a downloaded folder inside CAD folder for downloaded parts like motor and motor controller. Then i used notepad to draw a rough sketch on where everything goes and how it should look like without precise measurements. 

Then designed a Base of the vacuum bot using measurements of usual vacuum bots though not entirely just within the range and struggled with using the smart measurements since it turns out you have to go in sketch mode and target a specific plane for it to work. 

Then did some more coding like my bump switch and researched a little on how to code the sensors and found out their voltage changes with range so gonna do that tmr

<img width="1166" height="657" alt="image" src="https://github.com/user-attachments/assets/77817188-a5b6-48fb-abb3-37f1d26cefaa" />

**Total time spent:3 hour**

# November 30th: Designing the blower motor and added some parts

Still learning how do cad a lot of controls im not used to it yet so took me some time to make the blower motor i mean should have taken less time but i am not very good at this so it took more time editing and fixing it. i took the parts from [Grabcad](https://grabcad.com/)

added 2 motors and l298n motor controller 
[Series-BFB.pdf](https://github.com/user-attachments/files/36071892/Series-BFB.pdf)
this is the dimension of blower

<img width="1238" height="862" alt="Screenshot 2026-11-30 113549" src="https://github.com/user-attachments/assets/bca41106-e985-4f9d-b97b-ff3d6702d4fd" />
<img width="1917" height="1016" alt="Screenshot 2026-12-02 111924" src="https://github.com/user-attachments/assets/e5fbb7c2-d4d9-40e0-8de3-87a5369c74ef" />


**Total time spent:2 hour**

# December 2nd: Finishing the blower motor

Finally finished the blower motor had to fix the mounting hole on the right not being linked to the blower motor and was glitching out like it keeps moving and had to find out how to do it through claude and googles gemini to fix it by reversing the direction of mounting hole's boss extrude then readjusting its position cause turns out its actually like moving away from the blower motor then made the battery which was easy no problems occurred there.

<img width="1917" height="1006" alt="Screenshot 2026-12-02 114053" src="https://github.com/user-attachments/assets/22d0651d-538f-44bc-bf75-758ee885bcab" />

<img width="1917" height="1011" alt="image" src="https://github.com/user-attachments/assets/bc0315e0-4f00-472d-b34b-c8cf0a10f9bc" />
<img width="1917" height="1010" alt="image" src="https://github.com/user-attachments/assets/8ed8fd8f-eed9-4275-82b7-609a4192eba4" />


**Total time spent:1 hour 30min**

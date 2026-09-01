## Journal 1

Finally starting a new keyboard design! I have been thinking of building a small sized keyboard for a long time, either a split or a 40% of similar. I have also been interested in trying to hand-wire a keyboard just for fun and to learn about something new in the way. 

So, I looked about the keyboard layout editor and found out this keyboard called Planck. Interesting name and even more interesting in design and near perfect for my exact need. 

The KLE template had 5 1u keys, 1 2u keys then another 5 of the 1u keys. 

I actually don't know why, this actually felt pretty weird to me, it felt asymmetrical, even though it is symmetric.
<img width="835" height="292" alt="image" src="https://github.com/user-attachments/assets/1311185e-cc2a-41f5-b14c-48b9906164de" />

So what did I do? I removed two keys and added a 2u key in between. 

In my opinion this looks and feels more symmetric. 

<img width="827" height="292" alt="image" src="https://github.com/user-attachments/assets/8f0bd46d-34cd-457b-ab7a-5d049bacafb2" />

I then added some nice details about the design and how the layers I want inside KLE, just for reference. Pretty cool I guess.

<img width="829" height="295" alt="image" src="https://github.com/user-attachments/assets/c3151074-e5ea-44e7-8f1d-8108a0d35c90" />

In this, I also changed some positions of the switches like the Windows and Alt keys, the Tab and Escape key. (I couldn't comprehend seeing Escape below Tab)

Now I need to create a basic wiring diagram for this, then move on to case design.

#### Time Taken - 30 minutes to set up the overall KLE layout and designing.

## Journal 2

Since there is no PCB Building, I straightaway need to move to CAD. I already had the .dxf made from the Swillkb plate generator tool from the layout I made in the Keyboard Layour Editor.

I imported the dxf into fusion. Before this, I was researching about the hand-wired builds and found out that the official Planck repository has the same layout I am using, so for the screw holes, I went through it.

My plate dxf

<img width="1107" height="440" alt="image" src="https://github.com/user-attachments/assets/8222dac6-13ae-444e-9592-f35cf2b90d2f" />

The stl from the repo

<img width="1267" height="364" alt="image" src="https://github.com/user-attachments/assets/3a843423-c28d-4218-b431-8f2ab51b234f" />

Then I started adding my screw holes.

<img width="1109" height="488" alt="image" src="https://github.com/user-attachments/assets/7eb53ef3-d902-432e-b9b4-9b0e9c0ed930" />

How I did this was make two horizontal lines with the switch hole distance, then make a perpendicular from the midpoint.

After that, I took the midpoint of the perpendicular and made the circle there. Then used the center of the circle to make another smaller circle.

<img width="313" height="279" alt="image" src="https://github.com/user-attachments/assets/d2bedd2c-64da-4fd2-830f-3277f6ae31bd" />

I did the same for 5 more points

<img width="853" height="348" alt="image" src="https://github.com/user-attachments/assets/4afb493b-5284-46d6-8fbf-5988bbca8152" />

Then I extruded it. After looking at some tutorials and some discussion, I figured that a 3mm plate would work fine. So I extruded it to 3mm and then gave it a nice matte black color.

<img width="801" height="571" alt="image" src="https://github.com/user-attachments/assets/a99b2898-3fd6-428d-9245-296bb6f1f5ae" />

Now, I was worried that it would be a bit messy around the final swithes on the edge. The switch cutout is 14x14, and the actual switch casing is 15.6x15.6 mm which means 0.8mm on the side, the top view of the plate look pretty small but after some measurements there was plenty of space. 

Now I need to design the bottom base, a wiring diagram and if possible a nice proto with some switches on.

#### Time taken- 45 minutes to design the plate.

## Journal 3

Today, I finished the CAD portion. It was pretty tough to do it and took me a longer time than usual. Since handwired builds are kind of different, I followed a tutorial and reached some measurements.

Before all of that, I first downloaded a step file for the switch and then added a keycap to it. 
<img width="544" height="524" alt="image" src="https://github.com/user-attachments/assets/8f637336-95da-4060-accc-59d3a6620380" />

After that I struggled a lot to make a joint on both of these, so that I could align this.

Some tries later, it finally aligned from the top and I thought it was done.
<img width="587" height="762" alt="image" src="https://github.com/user-attachments/assets/e2a5f880-963d-4660-919e-df506b7149df" />

<img width="542" height="701" alt="image" src="https://github.com/user-attachments/assets/8f3292c1-1d5e-44a9-86dc-360e8894030e" />

I then looked from the bottom and found out that there was a really huge offset on one side, promting me to do it again.
<img width="628" height="490" alt="image" src="https://github.com/user-attachments/assets/c4224278-7d45-49ff-a4ef-62bffec027a8" />

I then used the rectangular pattern to lay everything out 

<img width="846" height="419" alt="image" src="https://github.com/user-attachments/assets/64bca1c1-a404-4169-9530-a07b6f579cae" />

<img width="1226" height="497" alt="image" src="https://github.com/user-attachments/assets/d4c4bc8c-1acd-4b06-8336-383d067f59f3" />

I then laid everything down except for the 2u keys, as they needed different offsets
<img width="1368" height="470" alt="image" src="https://github.com/user-attachments/assets/d4a01793-de12-4d4d-ac15-a402dde141fb" />

After the 2u keys, the bottom was looking perfect
<img width="1457" height="549" alt="image" src="https://github.com/user-attachments/assets/96fa4d36-cf94-413b-8f95-1b436e5cc9dd" />

Top view
<img width="1016" height="656" alt="image" src="https://github.com/user-attachments/assets/ba958372-25ea-4027-babb-104dab9c358a" />

Now, I moved to the base. I first made the sketch

<img width="1421" height="578" alt="image" src="https://github.com/user-attachments/assets/a1d6336c-50ce-4eae-acfa-ebb5ec97d7ad" />

Then extruded it with all holes 

<img width="1263" height="806" alt="image" src="https://github.com/user-attachments/assets/fb8ace04-91d8-4276-a388-b427a957bde4" />

Made the walls and then made the usb port

<img width="826" height="527" alt="image" src="https://github.com/user-attachments/assets/45e59987-64c1-4722-9590-53ab70025ece" />

<img width="643" height="399" alt="image" src="https://github.com/user-attachments/assets/fe6838bb-f17e-4939-9389-fee1330d43fe" />

At this point, I thought of having the mcu board on top of the base, which had a chance that it would collide with the pins of the switches, and nobody wants to short an mcu or bend a pin, I then made a hole and recessed it inside.
<img width="828" height="828" alt="image" src="https://github.com/user-attachments/assets/0056d5c0-c262-49b0-a996-f238e2de4bd4" />
<img width="847" height="897" alt="image" src="https://github.com/user-attachments/assets/eb4c2c85-d26d-415f-ad54-b9bdde4facd6" />
I also made some changes to the overall screw setup, with the bigger head part being on top and screwing into the bottom.
<img width="847" height="897" alt="image" src="https://github.com/user-attachments/assets/57b09f48-e8b3-407e-943b-7a9b4de7b403" />

Final look
<img width="1279" height="732" alt="image" src="https://github.com/user-attachments/assets/f07e8497-e73f-4540-8cdc-5b5fceedf42d" />

Now, wiring diagram and firmware is left.

#### Time taken - 2 hours 30 minutes for full case design.

## Journal 4

I completed the wiring diagram. Kinda bad but does the job. I stole the image from a vendor and then made it.


<img width="926" height="796" alt="Screenshot 2026-08-23 185720" src="https://github.com/user-attachments/assets/575b5a3e-e988-4da4-b838-4a582bf5dbf4" />


<img width="978" height="704" alt="Wiring diagram" src="https://github.com/user-attachments/assets/408d264e-bc1f-4a08-8762-451f5e1cac99" />

#### Time taken - 15 minutes

## Journal 5

After the entire design process, I moved to writing the firmware. Now, I am not experienced with QMK and keymaps.

This took me a lot of time because I had to setup everything and my keymap had to be made fully differently.

Even though I used the built in template in QMK, I had to make some changes and then make the keymap

<img width="772" height="417" alt="image" src="https://github.com/user-attachments/assets/fa3aa5b5-93af-461e-951f-fda3ed69ab6e" />

I also had to make layers for this because the planck is a tiny board and nothing is possible without layers. I have never setup layers before so this was a challenge.

I eventually found the function I need to switch between layers, the TT method.

I the started mapping the next layer.

<img width="538" height="76" alt="image" src="https://github.com/user-attachments/assets/0d8b59ba-4db7-4518-9927-417d84907046" />


For now, I added two layers, a function row and a number row. This is a pretty experimental keymap for me, so for a basic keymap, I will stop here.

<img width="1362" height="313" alt="image" src="https://github.com/user-attachments/assets/0ea8ff2d-81da-4487-ad8c-5ba1b14eebb8" />

Done!

### Time taken - 1 hour for writing QMK firmware.

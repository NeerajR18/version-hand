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

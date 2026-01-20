# Final Project Documentation

# Escape the Deadline

My information: Ye Yuan -- 24013761

Team work

Group members: Lihui Liu, Qingqing Ouyang, Chenyue Zhao, Zixiang Wang, Ye Yuan

## About the project
### Project Description
Escape The Deadline is an immersive interactive experience that aims to express the procrastination-anxiety cycle and the emotional dilemma that contemporary college students face under the pressure of DDL (Deadline) through dream-like visual language and perceptual interaction mechanisms. The project uses TouchDesigner, MediaPipe, facial tracking, particle system and other technologies to build a surreal, chaotic and symbolic space, simulating people's behavioral reactions and inner struggles in the process of "knowing that they have to complete the task but keep avoiding it."

### Technical Description
The project was built in TouchDesigner and uses MediaPipe for real-time facial tracking, capturing eye movement, blinking, and head rotation. These inputs dynamically influence particle systems, color gradients, and visual distortions in the dream environment. Custom shaders and interaction logic were implemented to create a responsive, immersive experience.

### Inspiration and research
The inspiration came from my own experience of procrastination under pressure. I often found myself stuck in a loop—knowing there’s work to do, but unable to start. This emotional state reminded me of dreams where you try to run but can’t move. I wanted to turn that invisible feeling into a visual, interactive space that reflects how anxiety and avoidance feel from the inside.We did a literature review and questionnaire.
<img width="487" height="479" alt="image" src="https://github.com/user-attachments/assets/0349d6f4-1584-425a-a01d-26fed370303b" />


This moodboard captures the surreal and disoriented feeling of procrastination. Floating clocks, distorted faces, and dream-like paths reflect the anxiety of frozen time and mental fog. It helped us define the project's emotional tone and visual direction.

<img width="1014" height="572" alt="image" src="https://github.com/user-attachments/assets/2782f090-0d6a-4255-af3d-1ae760693675" />



### My contribution to this project

Responsible for the facial tracking system and perceptual interaction, including:

1.Building and debugging all facial tracking modules in the project

2.ptimizing user distance perception and feedback with the camera in various spatial settings

3.Handling all audio processing in the project

4.Creating the presentation slides and giving the oral presentation

5.Conducting interaction flow testing

 <img width="922" height="503" alt="image" src="https://github.com/user-attachments/assets/150596cf-c682-4917-94d8-6ca85b0878ee" />
<img width="356" height="443" alt="image" src="https://github.com/user-attachments/assets/e9748d02-791c-4ced-9503-9ae857a1c81f" />
<img width="927" height="505" alt="image" src="https://github.com/user-attachments/assets/fc7057d0-d6af-4c7c-abd8-2bac7cabd165" />

In this project, I was responsible for building the perceptual interaction system using facial tracking data. I used the MediaPipe-based face_detector to extract eye and head position data, which was processed through a network of math, expression, switch, and merge CHOPs to dynamically control the camera’s XYZ position. This allowed the virtual environment to respond subtly to the user’s presence and gaze direction.
I also implemented distance-based interaction by adjusting camera feedback based on the user’s distance from the screen, ensuring smoother visual flow across different physical setups. In addition, I managed the audio component by integrating real-time sound responses into the environment. All visual layout, interaction timing, and logic were tested and adjusted based on feedback from user trials. I also designed the project presentation slides and gave the final oral presentation.
[Check the slides](https://docs.google.com/presentation/d/1vZ81VPzFtKaGak_NUP07rbEw1zmfiUW-lMjfoqfKN7A/edit?usp=drive_link)

## Final images
 <img width="1008" height="543" alt="image" src="https://github.com/user-attachments/assets/45904156-fdcc-4c52-b831-a2bf66a3d6eb" />
<img width="1010" height="543" alt="image" src="https://github.com/user-attachments/assets/94312234-8bae-4d3a-a248-6eb4bd70a99f" />
<img width="1016" height="545" alt="image" src="https://github.com/user-attachments/assets/2e17f5be-f1d7-4e21-99e7-8f09e89f659d" />
<img width="1011" height="532" alt="image" src="https://github.com/user-attachments/assets/0545463a-b87a-42df-b6f4-560c8011392e" />
<img width="1006" height="566" alt="image" src="https://github.com/user-attachments/assets/2030358c-3297-4509-8fc2-e3d521c8e655" />

## Link to the Touchdesigner
https://drive.google.com/drive/folders/1TpPn5AC3WWYW01LES_6VJ8tmbrbkO6qp?usp=drive_link

## Final video


 


https://github.com/user-attachments/assets/9b61c80c-8a62-4939-bdd2-ee2600626d9a




### revision plan

Based on the test feedback, we will optimize the project as follows: First, improve the response sensitivity of MediaPipe gesture recognition, optimize the coordinate matching range and trigger delay logic; second, enrich the alarm sound effect level in the Dream Core Tunnel, add a variety of rhythms and tones, and enhance the auditory tension; at the same time, add gradient animation when switching scenes to alleviate the abrupt jump; the facial recognition part will introduce filters to slow down tracking jumps and improve model scaling stability; in addition, we will adjust the floating degree of floating objects in the first scene to make it more guiding, thereby strengthening the tension connection between interactive behavior and psychological feelings.

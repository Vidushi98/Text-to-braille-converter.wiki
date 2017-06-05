Welcome to the Text-to-braille-converter wiki!
Team:- 4th DIMENSION
 
 
Members:- 
Sumitra (Team Leader)
Vidushi
Anupradiksha
Sanskruti
 
Project Name:-	Text to braille
						Converter
 
 
 
 
Online Searches
Basic Arduino tutorial
Arduino tutorial series videos on youtube by jeremy blum.
 
Piezoelectric Materials
https://appliedmechanicsreviews.asmedigitalcollection.asme.org/article.aspx?articleid=1395116 Piezoelectric effect in disturbance sensing 
http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=365235 piezoelectric rotary motors…..solid state motors
 
Actuators
https://www.youtube.com/watch?v=kaAz8TIeYHs
 
Iostream tutorials http://umich.edu/~eecs381/handouts/filestreams.pdf 
Reading from serial port and sending it to arduino http://arduinobasics.blogspot.in/2012/05/reading-from-text-file-and-sending-to.html 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 
Text to Braille Converter
Braille is a language for the blind. In braille each character is represented by six points arranged in a 2X3 matrix. Each point can have two orientations It is either protruding above the surface or in level with the surface. That way we can represent 2^6 different characters.
We will be simulating the braille language by controlling the positions of six pins through servo motors. Initially all pins will be at the same level as the board such that it would be undetectable. Later when we input characters through the serial input then the code will recognise the character and move the pins required to create the impression of that character. This impression can the be sensed by the finger of the user.
The text will be entered into the code via the serial input.
 
Example:-
Let us say that we sent the character ‘P’ via the serial input. The braille representation for p/P is . The arduino will send signal to the servo motors connected to these four pins to rotate slightly so that the three pins of first column and first pin of second column are all protruding above the surface now.
One major problem is that we can only represent one character at a time. To sort this issue we decided that we would represent all the characters one by one. The time lapse between representation of two consecutive characters can be adjusted according to the speed of the user.
 
Problems faced:-
Servo motors are not working properly no matter what we do. 
There was not sufficient space to adjust six motors.
 
Possible advancements:-
Due to shortage of memory on the arduino board we are not able to store large text files on it. We could also load various libraries on the board and automate the entire system if only the arduino board had enough memory space. Though it is possible to increase the memory of the arduino board by using SD shield we refrained from doing that due to cost and availability reasons.
Also we could add certain control buttons (pause/play, rewind, fast forward, etc). But arduino board was already not working properly with six output pins so inserting more output pins would not be a good decision.
 
Online Video link:-
 
Expense:-
Arduino Board (1)	:	Rs 480.00
Servo Motors (8)	:	Rs 1600.00
Double Sided Tape	:	Rs 30.00
Bond tite		:	Rs 50.00
AA batteries (8)	:	Rs 100.00
Battery holder		:	Rs 30.00
Bread board		:	Rs 90.00
Jumper wires		:	Rs 70.00
TOTAL		        :	Rs 2450.00

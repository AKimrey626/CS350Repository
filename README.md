# CS350Repository
In my first project, I worked on a Python program that used PWM to fade an LED in and out. The goal was to understand how duty cycles and frequency affect the way hardware behaves and how those changes look visually. In the second project, I created a server application that listened for serial commands and controlled an LED. This project helped me see how software can be used to send instructions that the hardware responds to, which gave me a clearer understanding of how the two connect.

I feel like I did a good job keeping the code fairly organized and making sure it was readable. I tried to structure the GPIO setup and exception handling in a way that made sense, and I also made sure the program reset the pins when it finished so the hardware was not left in a strange state.

There are definitely areas I could improve on. For example, I could expand the error handling to deal with more unexpected inputs or situations, and I think making the code more modular would make it easier to use again in different projects.

To get through these assignments, I used tools like the RPi.GPIO library, the Python serial package, and Raspberry Pi documentation. I also found circuit diagrams, class materials, and online resources helpful when I needed to troubleshoot or double-check my understanding.

The skills I practiced here seem like they will carry over into other projects. Learning how to work with hardware interfaces, use serial communication, and focus on writing code that is fairly readable are all things that I can see being useful again. These projects gave me practice that went beyond just reading about the concepts, which helped me connect the ideas with actual application.

I tried to make the code maintainable by keeping comments and variable names clear. I also added cleanup routines so the hardware would be left in a safe state after the program stopped. I think these steps will make it easier to adapt the code in the future if I want to expand on it or add new features.

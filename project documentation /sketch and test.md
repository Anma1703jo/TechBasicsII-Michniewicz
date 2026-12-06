# Inspo and Sketch

When I was looking on the internet for what could be made with the arduino, I stumbled upon a Youtube Channel that showed how it could be used for (media) art.
There was an artist mentioned that uses mirrors / metal panels connected to (I think) motors, so they move and while doing so give off a different pattern. 
Here is a link:
https://www.youtube.com/watch?v=kV8v2GKC8WA

Based on this I started thinking about using small mirror panels, arranged in a way to give a whole picture. Since I already tried engraving mirrors in the past
I thought about putting a floral design on there and connecting every panel to a motor on its own, so the whole image would seem as it is "breathing".

Here is a rough sketch of the whole thing:


# First Test

Before I'd get too exited about the idea, I started a small test if it would work, as I imagine. It is sunday and I didn't have a lot of stuff at home, so it is
super improvised, but it works.
Here is a video:

https://github.com/user-attachments/assets/35e8dbde-6e2f-48f2-9cd6-e5885c3ad9b8

The code I used is from the Arduino Docs. Simply to move the Servo 180 degress and back in the same speed.

```
#include <Servo.h>

Servo myservo;  

int pos = 0;  

void setup() {
  myservo.attach(9); 
}

void loop() {
  for (pos = 0; pos <= 200; pos += 1) {
    // in steps of 1 degree
    myservo.write(pos);            
    delay(20);                    
  }
  for (pos = 200; pos >= 0; pos -= 1) { 
    myservo.write(pos);            
    delay(20);                      
  }
}
```

I read, that it is possible to influence the servo, so the performance appears as more dynamic, or organic which would be my goal. This will be tackled in further testing.

I noticed that the way the strings are attached make a huge difference on how it works. Also the crepe making thing with paper and tape wasn't an ideal imitation for
the future mirror, hinge and base situation, but it's fine for now. I'll probably have to go to the hardware store and check out what options there are to build this thing.


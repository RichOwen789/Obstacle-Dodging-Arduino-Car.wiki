Welcome to the Obstacle-Dodging-Arduino-Car wiki!

The goal of this project was to create an autonomous car which drives around without running into walls or other obstacles.

There were a few challenges faced during this process. The most significant problem was that the ultrasonic sensor is cheap, under $5, so it did not take consistent readings of object distances. The differences in the readings was so significant, in fact, that in order to get relatively accurate measurements I had to average 100 readings together. This large sample size took about a second to acquire, so the updates were not as rapid as would have been preferred. This limited the speed at which the car could travel, so that made the project a bit less impressive seeming, overall.

I wanted to achieve an exploratory effect for the car, so the cart was made to randomly choose a direction, left or right, once an obstacle was encountered. Upon detecting a near object, the car was programmed to turn until a distance threshold was reached which was a bit greater than the threshold which initially triggered the car to turn. I chose to do this in order to avoid scraping the car against longer obstacles, such as walls. This way, the car turns until it is facing away from any wall that it encounters, rather than turning just a little and continually scraping the wall from the side as it travels along.

As demonstrated in the video of the car in action which can be found in this repository, the car did have one practical issue with avoiding certain objects. To show this, I put my foot in the path of the car, facing its direction of travel. As the car approached my foot, its Ultrasonic sensor sat too high to see my foot. So, it would sometimes try to keep moving forward even though my foot blocked its path. This problem was not easily solved, because the car has no convenient way of knowing whether or not it is actually making forward progress. This is especially true due to the inconsistent readings of the sensor, so it would not be feasible to compare its current distance from its surrounding objects to its past distances with the intention of measuring its forward progress by comparing the two. Fortunately, though, this issue was minor and was in general not a problem, because most floor-sitting objects in a room are typically much taller than the height of the sensor. Chairs, trash cans, walls, etc. were found to be easily detected and dodged after averaging many measurements together.

Here is a source I referenced to code the Ultrasonic sensor:
https://howtomechatronics.com/tutorials/arduino/ultrasonic-sensor-hc-sr04/

Here is a source I referenced to code the Servos:
https://www.arduino.cc/en/Reference/Servo
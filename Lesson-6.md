This lesson we worked on:

* [Introduction IoTEmpowered](Lesson-6-Introduction-IoTEmpowered)
* [Communicate with hardware over MQTT](Lesson-6-Communicate-with-hardware-over-MQTT)

## Reflection Stijn
The introduction of IoTEmpowered was for me too long. I understand that for the teacher it is his lifework and he is really proud of it, but it does not really interest me. I am interested in using his framework and create programs and products with it myself by using IoTEmpowered.

It was refreshing to see that a lot of things that I have been using in the past lessons are actually part of IoTEmpowered. I know that it is told to me, but I did not really categorize it until this lesson. On the otherside it also made me a little bit sad, because running a mqtt_broker, hosting an accesspoint and running node-red is all very easy and very helpfull while programming IoT. I would like to see those things implemented in such an easy way in other applications or frameworks as well. On the otherhand, I am always able to clone and use his github project.

A downside for me of IoTEmpowered is that it really focuses on the examples. The examples are really nice and work good in general, but it limits you also in your implementation. It is possible to write code yourself offcourse or to copy and change the code of the examples. However, if you want one ESP to both have a button and a LED that will turn on by pressing the button, then I think it gets already hard to implement that. To do that with two ESPs is really easy and well done in the framework. Maybe it is possible, but I do not see exactly how. A solution that I see for this is where you get something back, which gives you the freedom to do something with that. For example: You call the method of the button and it has an output value that you can use in your code and lateron give that as a parameter to your LED.

Other example:
> * var value = motion_sensor(motion, D4).withPrecision(10).and().anotherMethod();
> * if (value <= 100) {
> * led(led, D3, "on", "off").withIntensity(value);
> * }

I think to support something like the above would be really difficult to create. Besides, the framework is meant for students to get into IoT and is not specifically oriented for professionals that prefer a huge amount of freedom and a huge toolkit. I think if something like this will be possible and with the necessary documentation, that IoTEmpowered a lot of potential has not only inside the classroom but also in the work field. Currently, I would say that IoTEmpowered only has potential in the work field when you talk about prototyping. Since with prototyping, you want to prove your concept and it does not really matter how it works in the background. The looks and functionality are what prototyping is about.

TODO COMMUNICATE WITH HARDWARE OVER MQTT

## Reflection Fadi

In this lesson, we got a deeper view of IoTempower, in the lesson before we tried it out but I did not really understand the concept of IoTempower. The more I got to know how IoTempower worked the more I liked it actually, I think it's important to first learn the basics and how it works from the beginning because in IoTempower you only need to use prepared codes that do the job for you. Im looking forward to learn more about IoTempower.  
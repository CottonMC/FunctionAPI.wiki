Function api allows modders to implement their own systems to run behaviors.

You have to implement the [EventRunner](https://github.com/Frontrider/functionapi/blob/master/src/main/java/hu/frontrider/functionapi/events/runners/EventRunner.java) interface on the thing that you use to run the event. Then you have to add a [runner factory](https://github.com/Frontrider/functionapi/blob/master/src/main/java/hu/frontrider/functionapi/events/runners/EventRunnerFactory.java), that will be used to create a new instance of said runner given the id of the event. 

Lastly, you have to add the factory as a java service.
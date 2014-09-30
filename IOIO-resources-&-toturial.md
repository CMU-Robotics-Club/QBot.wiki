For the ioio toturial:
Go to the ioio document for all the resources


For the MDR Simple Navigator, we can understand the source code by dividing it into two parts: the android operation code part and the ioio part.

* Android part:
* * MDRNavigatorActivity.java : onCreate()
    Core function executed immediately after the app runs
    TextView and Button are all view objects.
        The property(like the size, location) is written in the xml file in the res/layout folder
        Those objects are inflated through findViewById(int id) method.
        We can let those objects control the data (e.g the signal input) by overriding setOnClickListener function

* * GenericDialogFragment.java :
    Use dialogFragment to display the info on the screen

* * Version.java:
    Display the format and the function

* IOIO part:
* * MDRNavigatorActivity.java : Looper class
    * * * setup() : set the button and control part before the function runs
        PWM signal related(need help)
        @@JoyStickMovedListerner is implemented by the quancomn or external library.
    * * * loop() : invoked continuously after setup
        Pass the latest PWM value to harware
    * * * other functions to help throw exception and make dialog
   
    



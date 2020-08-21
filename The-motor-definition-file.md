The motor definition file describes all the motors that are to be controlled. It is a json document
with a section for each motor.

Each section provides a name for the motor and then defines the gpio pins used to control the motor
as well as various other setings to control it's behaviour.

# The motors

There can be multiple motors controlled by a single motor controller:

    {
      "m1": {
        "motorclass": "A4988"
        # info about pins
        "stepmodes" : # named set of stepping modes for the motor
      },
      "left motor": {
         "motorclass": "ULN"
         # info about pins
         "stepmodes" : # named set of stepping modes for the motor
      }
    }

The motor names ('m1' and 'left motor' in this case) will be used as headings for sections on the web pages and are used
to identify the motor when using python code directly.

Within each motor there are definitions for the gpio pins used for the motor, the particular classes used to drive the
the motors, and values used for step timing - either constant or ramping.

# The motor classes

motorclass:
        This defines the class used to drive the motor, There are 2 classes defined

**A4988**  
A class to drive A4988, DRV8825 and similat stepper driver chips. 

**ULN**  
A class to drive ULN2003 for unipolar motors with simple switching. When driving in software mode PWN can be used to control the power for each winding. In DMA mode full power is always used.




Note that if there are no pins to control the microstep level then use the following:

::

 "microsteps": {
        "1": [
        ]
    }
 
timing parameters for stepping and ramping
__________________________________________


A number of modes can be defined for each stepper. Each mode defines in detail various how steps are timed.

These are defined in the section "stepmodes", and each is named:

::

 "stepmodes": {
     "slow1": {   # setup for stempmode slow1
     },
     "fullspeed": { # setup for stepmode fullspeed
     }
 }

Each step mode names a class used to generate step timings for this mode, and has a set of 
parameters that define the class' operation.

It also defines if the stepper is to be driven directly by software, or by pre-calculated memory
blocks that use DMA to drive the GPIO pins.

Direct software control uses code that drives each step in code in real time. This allows for immediate
and direct feedback of the timings, but also means that the timing of individual steps can vary because
of process scheduling and other characteristics of the software environment and operating system.
Ths limits the speed the motor can step to around the speed the motor can reach without any ramping. Timing
is typically accurate to around 1/1000 second, but can occasionally be worse. Single core processors (such as
raspberry pi zero) will have far more variability than multi-core processors.

Memory DMA control prepares step timings in advance (for however many motors are running in this mode), and 
thus provdes highly accurate timings in a very consistent manner for speed ramping and constant speed operation.
Timing should be accurate to 1 microsecond (see pigpio documetation for further details).
However because the timings are prepared in advance, timings cannot be immediately modified (for feedback control
for example). This technique typically prepares memory blocks 1/10 to 1/2 of a second in advance, so any changes
will have around this delay before they take effect.

 There are currently 2 step timing classes: stepramp1 and stepramp2. They share most settings but behave differently
 during ramp up / down.
 
stepmode parameters:
 
  "stepgenclass"
        This defines the class used for the step generator. The step generator provides
        a sequence of timing intervals for the step pulses to the stepper driver chip.
        Currently 2 versions are allowed, "stepramp1" and "stepramp1".
    "minstep"
        The shortest step interval that can be used. The step generator will never yield
         a result lower than this.
    "startstep"
        The step interval used when the motor starts from stationary
    "rampfact"
        When ramping, the step interval is re-calculated at regular intervals, each time
        it is recalculated using this value. The smaller this value the smaller the 
        incremental change will be. For example 0.01 means the timing interval will 
        change 1% each interval. See below for how this differs for the 2 timing classes.
    "rampintvl"
        When ramping, this is the time between recalculations. Smaller values of this and
        rampfact together will result in smoother changes to the step interval.
    "rampticks"
        This is a coarse meaure of the time needed to decelarate. It should be close to the 
        value of the ramputicks variable after a rampup completes. Calculating this value was
        proving difficult while keeping good timing, so this empirical approach is used.
 
stepramp1 and stepramp2 difference
..................................


    stepramp1
        the change applied is rampfact * the current tick interval. So the faster the current speed, the bigger the change
    stepramp2
        The change applied is rampfact * the difference between the smallest (fastest) interval and the current interval. The change
        in speed decreases as speed approaches the maximum speed. To prevent the ramp never actually reaching target speed,
        the smallest interval is scaled by 5%, the actual value is clamped to prevent any overshoot. 

The motor definition file describes all the motors that are to be controlled. It is a json document
with a section for each motor.

Each section provides a name for the motor and then defines the gpio pins used to control the motor
as well as various other setings to control it's behaviour.

# The motors

There can be multiple motors controlled by a single motor controller:

`  {`
    `"m1": {`
       `# more info about this motor`
    `},`
    `"left motor": {`
       `# more info about this motor`
    `}`
  `}`

The motor names ('m1' and 'left motor' in this case) will be used as headings for sections on the web pages and are used
to identify the motor when using python code directly.

Within each motor there are definitions for the gpio pins used for the motor, the particualr classes used when setting up
the motors, and values used for step timing and ramping.

# The motor setup classes
-----------------------

Each motor section starts with the name of the python class used to control the motor. (The name is mapped to a python class
in the dict *classlookups* defined in *stepperweb.py*.)

::

  {
    "m1": {
      "motorclass": "A4988",
    },
    "left motor": {
       "motorclass": "ULN"
    }
  }


motorclass:
        This defines the class used to drive the motor, There are 2 classes defined


"A4988" is the only value allowed. This works
        with A4988, DRVxxxx and similar simple stepper driver chips.
 
    
The motor pin definitions for the A4988 driver class
----------------------------------------------------

There are a number of gpio pins used to control the stepper motor. All apart from the "step" pin can be disabled (i.e. no actual pin is
available).

The pins are:

  "drive_enable"
      defines the pin which enables / disables the output stage of the chip.
  "direction"
      defines the pin which sets the stepper to go forwards / backwards.
  "step"
      defines the pin used to initiate a single step or microstep on the driver chip.
  "usteplevel" (microstep level)
      defines the pins used to control the microstep level the driver chip will use. It also
      defines the mapping from available microstep levels to those pins.

drive_enable and direction pins
_______________________________

These two pins are defined in the same way. Each can have the following parts:

  "pinno"
      The broadcom pin number for this pin. If the pin is not to be used (if it is set externally
      by dip switch for eaxmple), use -1.
  "value":
      This is the initial state the pin will be set to when the app starts. It must be one of the 
      values in "vlist" (see below)
  "closevalue":
      This defines the action taken when the app closes. If not present or none, then the pin reverts
      to input mode when the app closes. Typically used to set the drive_enable pin to disable the
      output stage when the app exits
  "vlist"
      This is a list with 2 entries. The first entry is used for low level on the output pin,
      the second value for high level on the output pin. so "disable", "enable" on the drive_enable pin
      defines that logic 0 disbles the output, and logic 1 enables it.
      As the A4988 (along with many other similar chips) uses logoc 0 to *enable* the output
      stage, theses chips use a vlist "enable", "disable". The internal code uses the strings
      "enable" and "disable", these 2 strings must be in the vlist, only the order can be changed.
      
      Likewise to invert the motor direction without changing anythong else, use "R", "F" instead of
      "F", "R".

::

  {
    "m1": {
      "direction": {
          "pinno": 18,
          "vlist": [
              "F",
              "R"
          ]
       },
       "drive_enable": {
            "pinno": 25,
            "value": "disable",
            "closevalue": "disable",
            "vlist": [
                "enable",
                "disable"
            ]
        },
    }
  }


step pin
________

The step pin is slightly different to the other pins:

  "pinno"
      The broadcom pin number for this pin.
  "pulsetime"
      The length of the trigger pulse in microseconds.
  "pulse1"
      true (the default) if the trigger is pulse high, false if the trigger is pulse low
 
usteplevel
__________

 This defines the pins used to control the microstepping level.
 It defines the set of pins used, the mapping of microstep levels onto those pins and the initial
 value setup.
 
   "pins"
       a list of dicts, each with a single entry "pinno" defining a pin mumber
   "microsteps"
       a dict with keys as the microstep level (in text). These must all be powers of 2.
       the value against each defines the value of the pins defined in the pins section, in that order.
   "value"
       The value that will be initialised when the app starts.

::

    "usteplevel": {
        "pins": [
                {"pinno": 24},
                {"pinno": 23},
                {"pinno": 22}
            ],
        "value": 2,
        "microsteps": {
            "1": [
                0,
                0,
                0
            ],
            "2": [
                1,
                0,
                0
            ],
            "4": [
                0,
                1,
                0
            ],
            "8": [
                1,
                1,
                0
            ],
            "16": [
                1,
                1,
                1
            ]
        }
    }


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

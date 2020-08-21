For some very simple testing, a motor definition file can be amended to define the correct pins.

Start with a single motor; copy one of the sample json files and edit it to define the correct pins. The step timings can be temporarily adjusted through the web page.

## unipolar motor via a ULN2003 or similar chip

Start with the file **motorunipole.json**:

Edit the line

    "drive_pins": "6 5 7 8",

and change (if necessary) the 4 pin numbers to the broadcom pin numbers you have connected in the order they appear on the chip - they order can be be reversed to make **forward** rotate in the correct direction, but if the order is not **1, 2, 3, 4** or **4, 3, 2, 1** the motor may behave erratically.

## biploar motor via A4988, DRV8825 or similar chip

start with the file **motor8825.json**:

The broadcomm pins numbers for drive enable, direction, step and microstep level selection need to be changed (if neccessary). The json file also allows any of these pins to be setup as **not connected** (for example if they are hardwired).

The drive enable, direction and step pins are all defined in their own subsections.

### Step pin

        "step": {
            "pinno": 27,
            "pulsetime": 2,
            "vlist": [0, 1]
        },

The fields in the step pin are:

**pinno:**  
the broadcom pin number connected to step

**pulsetime:**  
the time in microseconds the pulse is "on"

**vlist:**  
[0,1] for pulse high, [1,0] for pulse low
 
### Direction pin

        "direction": {
            "pinno": 18,
            "vlist": [
                "F",
                "R"
            ]
        },

The fields in the direction pin are:

    pinno: the broadcom pin number connected to step

    vlist: ["F", "R"] if low is forward or ["R", "F"] if low is reverse. Use one or other setting to make forwards rotate in the correct direction

Note that the two values must be "F" and "R" as these are coded into the software

### Drive enable pin

       "drive_enable": {
            "pinno": 25,
            "value": "disable",
            "closevalue": "disable",
            "vlist": [
                "enable",
                "disable"
            ]
        },

The fields in the drive_enable pin are:

    pinno: the broadcom pin number connected to step
    
    value: the setting that will be setup when the app starts

    closevalue: If you want the pin to be left in output mode with the drive enable set a specific way when the app shuts down, put "enable" or "disable" here, To let the pin revert to input mode, remove this line.

    vlist: ["enable", "disable"] for enable low, ["disable", "enable"] for enable high. The values "enable" and "disable" must be used as they are coded into the software


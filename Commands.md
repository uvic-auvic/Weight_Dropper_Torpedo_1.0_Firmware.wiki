|Command|Argument|Done?|Full Name|Function|Example|Returns|Calculation|
|---|---|---|---|---|---|---|---|
|RID|N/A|No|Return ID|Returns the board name|RID\n|Weight_Dropper_Torpedo_1.0\r\n|N/A|
|FTx|1 or 2|No|Fire Torpedo| Fires the selected torpedo| FT1\n| ACK\r\n| N/A|
|FTA|N/A|No|Fire All Torpedos| Fires all torpedos| FTA\n| ACK\r\n| N/A|
|RMdyyy| 0 - 360| No| Rotate motor yyy degrees| Rotates the stepper motor the specified degrees in the specified direction| RM180\n| ACK\r\n| N/A|
|STP|N/A|No|Stop Motor| Stops stepper motor| STP\n| ACK\n|N/A|
|MSyy|1, 2, 4, 8, or 16| No| Set micro step| Configures the micro stepping capability of the stepper motor| MS16\n|ACK\n| N/A|
|PEMy| 0 or 1| No| Motor Driver Power Enable| Enables or disables the motor driver chip| PEM1\n| ACK\n| N/A|

*All bytes are LSB*

'x' = Torpedo number (1 or 2)

'y' = Argument (one byte)

'd' = Direction (F or R)

'#' = One byte

'a' = byte returned in ascii format
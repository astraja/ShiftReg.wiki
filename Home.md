ShiftReg Arduino is a library that helps to interact with 74HC595 Shift Register.

1. Create ShiftReg object providing 3 pins:
`ShiftReg shiftReg(4,5,6); 
// ShiftReg(int dataPin, int latchPin, int clockPin);`

2. Initialize object with begin method:
`shiftReg.begin();`

3. Send byte data to Shift Register with sendData method:
`shiftReg.sendData(databyte);`



How to connect 74HC595 with Arduino

![image](https://github.com/astraja/ShiftReg/assets/141268345/e62052dd-af29-4ba4-8a30-13ce6b825ed0)
![image](https://github.com/astraja/ShiftReg/assets/141268345/5a993ba4-e1cf-4a00-bf16-5034c10a45d1)



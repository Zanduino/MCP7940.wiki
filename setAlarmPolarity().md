
Function is called to set the alarm pin polarity. It has one boolean parameter which determines the polarity as described in table 5-10 of the datasheet.

<table>
<th>Polarity</th>
<th># Alarms</th>
<th>Description</th>
<tr><td>0</td><td>One</td><td>MFP high when no alarm, low on alarm</td></tr>
<tr><td>1</td><td>One</td><td>MFP low when no alarm, high on alarm</td></tr>
<tr><td>0</td><td>Two</td><td>MFP high when no or one alarm, low when both alarms off</td></tr>
<tr><td>1</td><td>Two</td><td>MFP low when no alarm, high when either or both alarm triggered</td></tr>
</table>

***

### Example:
    ...
    MCP7940_Class MCP7940; // Create an instance of the MCP7940
    ...
    void setup() {
      Serial.begin(SERIAL_SPEED);
      while (!MCP7940.begin()) { // Initialize RTC communications
        Serial.println("Unable to find MCP7940. Checking again in 1 second.");
        delay(1000);
      } // of loop until device is located
     uint8_t alarmType;
     MCP7940.setAlarmPolarity(true); // pin goes high when alarm is triggered
     MCP7940.setAlarm(0,7,DateTime(2017,8,5,18,30,0)); // Alarm 0 triggers at 18:30:00 on 2017-08-05
     while (MCP7940.getMFP()); // loop until an alarm is triggered
     MCP7940.setAlarmState(0,false); // Turn off the alarm
    ...

This function is used to get the alarm settings and alarm type from one of the 2 builtin alarms of the MCP7940. The function returns a DateTime class value but the year will always be 2000 as the alarms don't store the year. The alarmType parameter is modified in the function call and returns values as below:
<table>
 <th>alarmType</th>
 <th>Description</th>
 <tr>
  <td>0</td>
  <td>Alarms off</td>
 </tr>
 <tr>
  <td>1</td>
  <td>Minutes match</td>
 </tr>
 <tr>
  <td>2</td>
  <td>Hours match</td>
 </tr>
 <tr>
  <td>3</td>
  <td>Day-of-Week matches</td>
 </tr>
 <tr>
  <td>4</td>
  <td>Date matches</td>
 </tr>
 <tr>
  <td>7</td>
  <td>Seconds, Minutes, Hours, Day-of-Week, Date and Month match</td>
 </tr>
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
     MCP7940.setAlarm(0,7,DateTime(2017,8,5,18,30,0)); // Alarm 0 triggers at 18:30:00 on 2017-08-05
     DateTime alarmTime = MCP7940.getAlarm(0,alarmType);
     Serial.print("Alarm 0 is set to type ");
     Serial.print(alarmType);
     Serial.print(" and the day is set to ");
     Serial.println(alarmTime.day());
     while (MCP7940.getMFP()); // loop until an alarm is triggered
    ...

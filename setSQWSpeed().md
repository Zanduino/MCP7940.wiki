This function sets the frequency of the square wave output on the MFP and can be set to a number from 0 to 3 as per the table below. Setting the speed does not enable the square wave output on the MFP, that needs to be done using  the [setSQWState](https://github.com/SV-Zanshin/MCP7940/wiki/setSQWState()) function. The current setting can be read using [getSQWSpeed](https://github.com/SV-Zanshin/MCP7940/wiki/setSQWSpeed()).
<table>
 <th>Square Wave Speed</th>
 <th>Description</th>
 <tr>
  <td>0</td>
  <td>1 Hz</td>
 </tr>
 <tr>
  <td>1</td>
  <td>4.096 kHz</td>
 </tr>
 <tr>
  <td>2</td>
  <td>8.192 kHz</td>
 </tr>
 <tr>
  <td>3</td>
  <td>32.768 kHz</td>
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
     MCP7940.begin(); // start with compile date-time
     MCP7940.setSQWSpeed(2); // set SQW to 8192 Hz
     MCP7940.setSQWState(true); // turn on the square wave
     ...
     Serial.print("Square wave speed setting is ");
     Serial.println(MCP7940.getSQWSpeed());
    ...

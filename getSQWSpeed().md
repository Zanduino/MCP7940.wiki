This function returns the frequency of the square wave output on the MFP. If the square wave signal is not enabled using the [setSQWState](https://github.com/SV-Zanshin/MCP7940/wiki/setSQWState()) function then this value is undefined. The integer return value is between 0 and 3 and the values represent speeds as shown below:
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

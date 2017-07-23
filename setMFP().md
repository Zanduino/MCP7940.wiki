This function is used to set the MCP7940's MFP pin. This is a multifunction pin output pin that can be set to either output a square wave or to be set to either high or low when an alarm or other condition occurs. It can only be set manually when not being used for either of the aforementioned purposes and attempting to set the value when it is in use as a square wave output or for either of the two builtin alarms will result in nothing happening. 
Although the MCP7940 allows the alarm condition to be asserted as either high or low, the library uses high condition as the default, unasserted, condition and when an alarm is triggered the pin will be pull low.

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
     if (MCP7940.setMFP(false)) Serial.println("Successfully set MFP to false");
                           else Serial.println("Unable to set MFP pin.");
    ...

## deviceStop();

This function will stop the oscillator and has no effect if the oscillator is already stopped. It returns a boolean value representing the oscillator state, If the value is true then the oscillator was not stopped.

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
      Serial.println("Turning off oscillator.");
      if(MCP7940.deviceStop) Serial.println("Error, unable to stop oscillator");
    ...

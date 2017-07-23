Function returns the value of the MCP7940's day-of-week setting. This value is user-settable and is set by default in the [adjust()](https://github.com/SV-Zanshin/MCP7940/wiki/adjust()) function to a value for the date where Monday equates to 1 and Sunday equates to 7. The value can be changed using [weekdayWrite()](https://github.com/SV-Zanshin/MCP7940/wiki/weekdayWrite())with no effect to the RTC's DateTime value.

***

### Example:

    ...
    MCP7940_Class MCP7940;        // Create an instance of the MCP7940
    ...
      MCP7940.adjust(DateTime(2017,07,23,12,0,0)); // Set clock to 2017-07-23 12:00:00
      Serial.print("Day of week for 2017-07-23 is ");
      Serial.println(MCP7940.weekdayRead);
    ...

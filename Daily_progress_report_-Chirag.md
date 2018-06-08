## Day-14 (8/06/2018)
Implementation
* RF tag data was implemented on ARDUINO pro mini. Care had to be taken to send the data together as bits and not in ASCII.
*The sent data was verified using hyper serial port and the response was also verified using the same. The correct response was obtained and verified using an online hex to little endian converter.
* The response was received in char array on Arduino and the same was verified by printing on hyper serial port. 
* The same was verified using STM32f303CB by compiling in Keil.
* Pluto X code was modified to get the same functionality. i.e. a button press sends request and the response is verified by connecting the rx pin of stm32 to the rx of USB -TTL converter.
* By modifying plutopilot.cpp same could not be obtained hence the main file was modified and the response is being obtained but the data rate is not controlled athe button doesn't seem to be working hence further modification will be carried out.

## Day-13 (7/06/2018)
Implementation
* Progress was presented.
* RF tag related UART configuration was researched. API guide of the DWM1001 specifies in detail the necessary TLV format for getting the location from the TAG.
* Following the steps provided in the UART guide the request data was sent to the TAG using an Arduino and using serial terminal through a USB - TTL converter. But the response couldn't be verified.
* RPi example provided by DecaWave was tried but the same could not be implemented due to compilation errors. 
* Realterm - a serial app was used to send the request in hex. The response was obtained. The error seems to be in the method of sending which involved sending the first and second bytes separately but sending them together separated by space helped in resolving the same and response was obtained on the terminal.

## Day-12 (6/06/2018)
Implementation
* RF tags were properly attached to the walls using rope and double sided tape and they were reconfigured.
* RF tag related UART configuration was studied. Libraries for the same weren't available from the manufacturer but after going through the documentation and forum it was realized that examples for RPi were provided.
* Pixhawk was setup on the drone and esc were calibrated to test the bldc motors but it was realized that a ppm encoder was necessary to calibrate RC transmitter / Reciever which in turn was required for testing.
* The receiver was used directly for testing the bldc motors and each motor was tested individually.
* Presentation for the weekly progress was made.
* Multiwii Serial Protocol and msp library function of CleanFlight was understood through Simran Sir. 

## Day-11 (5/06/2018)
Implementation
* Setup RF tags on the table but the distance was very less in between
* The tags were set up on the walls and each anchor and tag was configured.
* Localization was verified using DecaWave android app
* A program to blink led was written and incorporated in the Pluto X firmware and successfully tested.
* It was understood that the delay using for function wasn't working on the pluto x and hence the timer api was used provide delay
* Pixhawk was setup and telemetry between Ground Control Station and pixhawk was established. A GPS fix was obtained for the same. 

## Day-10 (4/06/2018)
Implementation
* Workshop on TRIZ

## Day-9 (3/06/2018)
Implementation
* USB - TTL was tried using Arduino TX-RX pins to completely understand the working of it. DTR pin was not necessary and this point was understood. 
* USART2 was implemented on PLUTOX board (successfully) using RX interrupts and TX using polling method.
* A program to echo data was written
* Restructured the GitHub content and codes, references and related documentation were updated.

## Day-8 (2/06/2018)
Implementation
* USART configurations of STM32f303 and configuration registers were researched.
* USART was tried on PLUTOX board (Not Successful)
* USB to TTL was also tried but satisfactory results weren't obtained
* Attended the Yoga session

## Day-7 (1/06/2018)
Implementation
* Timer configurations of STM32f303 and configuration registers were researched.
* Timer Interrupt was implemented and a LED was toggled on overflow. 
* Updated the testing codes on github in STM32f303 sample folder
* Attended the Yoga session

## Day-6 (31/05/2018)
Implementation
* External Interrupt was implemented and a LED was toggled on both falling and rising edge. 
* Updated the testing codes on github in STM32f303 sample folder
* Attended the talk on geopolitics

## Day-5 (30/05/2018)
Implementation
* GPIO register programming for digital o/p was tried on PlutoPilot.cpp but the output was not observed. Various different 
  configurations were tried for setting up the same but was not successful. 
* Implemented digital read on STM32f303CB using keil
* Implemented a project of controlling led using a push Button
* Interrupt registers on STM32f303 was researched.

## Day-4 (29/05/2018)
Implementation
* GPIO register programming for digital o/p 
* Working on GPIO digital output
* Keil setup was done using reference from http://fabioangeletti.altervista.org/blog/set-up-keil-for-stm32-discovery-boards/?doing_wp_cron=1527586535.4905180931091308593750
* Uploaded HEX file on pluto x --> o/p obtained using std peripheral library (reference https://makbit.com/web/firmware/tutorial-getting-started-with-stm32f3-discovery-board/)
* Some issues regarding flashing of code were faced and issue of disconnecting og Pluto Monitor when connecting to app was observed. it was resolved by keeping a single project active in cygnus and by cleaning and rebuilding files.

## Day-3 (28/05/2018)
Implementation
* Learnt GPIO register programming digital o/p 
* Working on GPIO digital output
* Tried implementing the same on Pluto X (no output was obtained)
* Pin mapping of Pluto X was verified and identified four methods for GPIO interfacing
1. stm32_hal libraries
2. stm32 std peripheral libraries --> Implemented this
3. stm32 without libraries --> Implemented this
4. stm32 using pluto x peripheral libraries

## Day-2 (26/05/2018)
Implementation
* Implemented timer APIs of Pluto X
* Working on GPIO digital output --> code was written all dependent headers were included and errors were removed. Physical mapping of pins and corresponding unibus_t was tried.
* Uploaded the test codes on github
* Soldered berg strips on the pluto x shield.

## Day-1 (25/05/2018)
Reading
* DWM1001 
* Downloaded Decawave app and went through the procedure of setting up a network of the same.
Implementation
* Setup the Cygnus environment for Pluto X
* Created new project
* Uploaded the DebugAPIs code from drona aviation github page on pluto x
* Controlled the RGB Led on the Pluto X
* Created the tutorial for running the first program on Pluto X on Github wiki
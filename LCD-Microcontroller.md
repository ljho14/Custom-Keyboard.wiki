**Goals**  
* Can Communicate over UART:  
This is fairly common so not many worries but I will be using UART to communicate between the two MCUs so it is important that it is available.
* High Clock Speed:  
A high clock speed is required to communicate with the LCD so that it may be able to transmit the image data at a speed that is fast enough to ensure smooth animations. This is dependent on a few things: the LCD's dimensions, the bits per pixel, and the frame rate of an image. My ideal clock speed is one that can support up to 30 fps with 16 bits per pixel on an LCD that is 320 X 240. These numbers are due to change but based on these requirements the SPI clock would need to be at least 37 MHz which means the MCU frequency would need to be at least 74 MHz. Of course, finding an MCU that has a bit more wiggle room in terms of throughput is definitely ideal so the minimum frequency I am looking for is probably 100 MHz. This will provide me with enough ceiling room so that I may be able to increase things like fps or screen space.
* Sufficient RAM Space:  
Mostly bitmaps will be transmitted from the SD card to the LCD over SPI and will be loaded into the LCD's onboard memory. This is convenient since it doesn't demand that the MCU store the image data but I would still like for there to be enough RAM space to fit a single frame buffer for the opportunity of creating unique animations and images. Using a 320 x 240 display with 16 bits per pixel this would require a frame buffer of roughly 154 KB. In order to ensure there is enough RAM for calculations and other firmware being loaded onto the chip an ideal RAM space for the MCU would be around 256 KB of RAM.

**Pre-Requisites**  
* LCD Display: Although I have some rough estimates on how much RAM and clock speed I need these numbers are due to change once I have decided on what LCD I find best for the MK02.  
* LCD Driver: Once an LCD has been chosen, the appropriate drivers for the LCD must be either found or written myself and the MCU chosen will probably reflect that. For instance, if an Adafruit LCD is chosen then I can easily find an Arduino board that meets my requirements and use their available drivers. 

**Acquirement**  
I will likely purchase the board from Amazon or DigiKey and details will be in the Parts List.
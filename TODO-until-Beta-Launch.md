These things need to be done for the upcoming beta launch:

  * Make bootloader work.
  * Describe how to get your Hexabus up and running, and test the description (Pairing, radvd if necessary (yes, it works without it most of the time), getting your devices to "see" each other, ...)
  * Describe simple basic use cases (i.e. control a plug from a hexaswitch/hexapush device)
    * Control one / several plugs from a pushbutton
    * AutoOff with one or multiple plugs, Master/Slave system
    * Temperature sensor
    * Power monitoring your appliances with hexalog
    * Control Plugs from your PC, view the power meter reading on your PC
  * There are some already described. We should clean them up a little (so that they are comprehendable without prior hexaknowledge) and link them from a nice landing page.
  * Compile stable firmware images
    * A number of images should be provided for different standard use cases, so that the testers only have to modify the state machines in order to get functional devices
    * Determine what images we should provide, and what the config settings on these images are
    * Make sure they work with the bootloader
  * Document which endpoints are reserved
    * Make some example code for device-descriptor with high (non-reserved) endpoints enabled
  * in case dev-boards are handed out: Make it clear that the MAC adress has to be set before the boards can be used!
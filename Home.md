## General Description

![image](https://github.com/SequentMicrosystems/8inputs-rpi/assets/63238534/cff5538e-f015-4e1e-93a9-7e622e60ac76)

The 8-INPUTS card is a stackable expansion card for Raspberry Pi. It is compatible with all Raspberry Pi
versions from Zero to 5. It offers a compact and inexpensive solution for adding up to 64 universal inputs
to your Raspberry Pi project. Optically isolated inputs can process signals from 3V to 24V, or from 120V
to 240V, AC or DC.

Pluggable connectors make the card easy to use when multiple cards are stacked up.

Each input has a corresponding LED installed on the long side of the card which turns on when the input
is activated. A LED also shows when power is applied to the board. A pushbutton permits the user to
issue a command to Raspberry Pi or to shut it down (a script is required for the desired application).

The card has also an RS485 driver which can communicate with other industrial equipment using the
MODBUS protocol.

Mechanically, the 8-INPUTS card adheres to the Sequent Microsystems Modular Industrial format. It can
be installed in the free 3D printable stackable enclosure. All the cards in this format have the same
mechanical specifications.


## Features

- Eight universal optically-isolated inputs
- Read 3V-24V or 120V-240V AC/DC signals
- Eight layer stackable to 64 inputs
- LED Indicators on each input
- Pluggable connectors (26-16AWG wires) on all inputs and relay contacts
- RS485 Port with TVS protection
- Command Line, Node-RED and Python Drivers

Up to eight cards can be stacked on top of one Raspberry Pi. The 8-INPUTS cards share a serial I2C bus
using only two of the Raspberry Pi’s GPIO pins to manage all eight cards. This feature leaves the
remaining 24 GPIOs available for the user.


## What'S In Your Kit

1. 8-INPUTS Card for Raspberry Pi

![image](https://github.com/SequentMicrosystems/8inputs-rpi/assets/63238534/a9a3eec0-92c5-4922-8b09-5d635cad03fd)

2. Mounting hardware
    - Four M2.5x18mm male-female brass standoffs
    - Four M2.5x5mm brass screws
    - Four M2.5 brass nuts

![image](https://github.com/SequentMicrosystems/8inputs-rpi/assets/63238534/3c711b16-00df-44bf-b636-be42ac80e69a)

3. Two jumpers.

![image](https://github.com/SequentMicrosystems/8inputs-rpi/assets/63238534/07f5113c-bab8-4276-9e46-d94082bdd480)


4. All the required female mating connectors.

![image](https://github.com/SequentMicrosystems/8inputs-rpi/assets/63238534/b8d6c4a8-1c2e-4cc0-b7ad-a4b3283b1f9a)


## Quick Start-UP Guide

1. Plug your 8-INPUTS Card on top of your Raspberry Pi and power up the system.

2. Enable I2C communication on Raspberry Pi using raspi-config.

3. Install the `8-INPUTS` software from github.com:

```bash
git clone https://github.com/SequentMicrosystems/8inputs-rpi.git
cd 8inputs-rpi
sudo make install
```

4. Runs the software
```bash
8inputs
```
> The program will respond with a list of available commands.


## Board Layout

![image](https://github.com/SequentMicrosystems/8inputs-rpi/assets/63238534/5adf1976-4b19-46e3-9165-0793aa6f65ab)

The 8-INPUTS card comes with appropriate mounting hardware. Up to eight cards can be stacked on top
of one Raspberry Pi.

Eight LEDs indicate the status of their respective inputs. A LED is lit when the corresponding input is
active. The General Purpose Pushbutton GPB is connected to pin 37 of the Raspberry Pi GPIO connector
(GPIO26). In order to use the pushbutton you need to write a shell script to accomplish the desired
function.

The three right-most positions of the J2 jumper are used for selecting the stack level (see next section).
The left position is used for the RS485 port. The port is driven by the serial pin of Raspberry Pi. Install the
jumper if you want to use the RS485 port. Remove the jumper if the serial port of Raspberry Pi is used
for another purpose.


## Interrupts

Transition of any input is causing pin 29 of the GPIO expander to go low. If you do not want to poll all
the inputs, you need to write an interrupt handler to detect the change.


## Stack Level Settings

Up to eight 8-INPUTS Cards can be installed on top of one Raspberry Pi. The 8-INPUTS Card shares the
same I2C address with the 8-RELAYS, 8-MOSFETS, 16-INPUTS AND 16-RELAYS cards. If a combination of
these cards is used in the same stack, a total of eight cards can be installed.

The 8-INPUTS card is controlled by Raspberry Pi using only the I2C interface. The card occupies the
address space 0x20 - 0x27. The local address can be configured using the Stack Level Jumpers or DIP
switches. A maximum stack of eight cards requires a total of 12 jumpers.

Cards can be installed on Raspberry Pi in any order. The 3 position jumper or DIP switch is selecting the
stack level of the card, as follows:

![image](https://github.com/SequentMicrosystems/8inputs-rpi/assets/63238534/40302207-9b0c-4b65-a8d8-0f0cc344a800)

To find out the stack level of all the cards installed in your system run the command line with the “-list”
option.

## RS-485 Communication

The 8-INPUTS cards card contains a standard RS485 transceiver which can be accessed by the serial port
of the Raspberry Pi. In order to enable communication, the jumper labeled RS485EN on J2 connector
needs to be installed.

## Power Requirements

The 8-INPUTS card requires +5V power, supplied either from the Raspberry Pi expansion bus, or from its
own pluggable connector.

**Raspberry Pi** current consumption:
- **250 mA** @ +5V (could be as high as 2A)

*8-INPUTS Card** current consumption:
- **10** mA @ +5V


The connector which powers the card can supply up to 4A and is protected by a 3A resettable fuse. We
recommend using a 5V regulated power supply rated at 3A or higher. The 8-INPUTS card can be stacked
up to eight levels. A multi-stack configuration can be powered from any of the cards.


## Mechanical Specifications

![image](https://github.com/SequentMicrosystems/8inputs-rpi/assets/63238534/f1f3f56d-daac-45c5-b04f-d3ef80f8861f)

The card is compatible with any card manufactured by Sequent Microsystems and can be mounted in
any order. You may also mix cards from other vendors, assuming they do not use the same I2C address.
It can be installed in the 3D-printable modular enclosure available for download from our website.


## Software Setup

1. Have your Raspberry Pi ready with the [latest OS](https://www.raspberrypi.com/software/).

2. Enable I2C communication:
```bash
sudo raspi-config
```

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/4b93204a-8db0-468b-a18e-b60b4f5c4a14)

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/affc465d-70b1-48da-9c72-4738f5d4d634)

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/e6b73bcf-a14a-4588-b693-0d00064c00dd)

3. Install the `8inputs` software from github.com:

```bash
cd
git clone https://github.com/SequentMicrosystems/8inputs-rpi.git
cd 8inputs-rpi
sudo make install
```

4. Run the software:
```bash
8inputs
```
> The program will respond with a list of available commands.

- Run `8inputs -h` for online help.

- After installing the software, you can update it to the latest version with the commands:
```bash
cd ~/8inputs-rpi
git pull
sudo make install
```
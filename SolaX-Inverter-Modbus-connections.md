I decided to write this page, because I describe this in discussions again and again.
I hope that this will help you to understand how to do wiring and setup correctly.

# Modbus hardware = wires
Modbus in *single* master, multiple slave on electrical level.
You can even destroy your devices with overcurrent if you connect multiple master devices. Most probably modern devices will have protection, but why to try.

## Master device
On physical bus (2-wire) there is allowed only one.
It drives all communication on bus and slave devices only respond to its queries.
Is confusingly sometimes referred as modbus Client?? 

### SolaX inverter as Modbus device
It is set by configuration. I have access only to my SolaX X3-G4, but you can should find similar settings on other types.
- COM485 - act as slave device
- EV charger - act as master device, reads and writes from EVC.
- DataHub - ?
- AdaptBoxG2 - ? probably master device
- EVC&AdaptBoxG2 - ? master device writing to poth EVC and AdaptBox

For power meter device there is second Modbus where inverter acts as master all the time reading values from up to two meters.

### SolaX EVC as modbus device
There are two modbus connections.
RJ45/A1B1 are interconnected and are always slave device listenning for Inverter or any other master.
A2B2 used for cascading EVCs. If you set "Parallel" funstion it starts acting as master and write data to second EVC.
I have no prove if A2B2 can act as slave, but it is possible.

##  Slave device
Multiple slave devices can be daisy chained. You have to assign unique ID to each device.
It listens all the time silently and only if it detects request for own ID, than responds.

From electrical point it should be daisy-chain not star. Short branches are usually acceptable.
Modbus bus can be very long. If you need to make it longer, take care about electrical characteristics.
If you under 10 meters you don't have to care.


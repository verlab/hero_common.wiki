In this tutorial, we provide the list of electronic components and show a step-by-step how-to assembly of the components in the PCB. 

> **The electrical design is open-source and was developed using [Autodesk Eagle](https://www.autodesk.com/products/eagle/overview?term=1-YEAR&tab=subscription) software.**: If you want to extend/modify it, the project is available [here](https://github.com/verlab/hero_common/tree/nodemcu/hero_resources/schematic/EAGLE/projects).

In the end, it is expected to get a PCB like in the figure below.

![hero_board](https://user-images.githubusercontent.com/14208261/164267370-3bc3a2c2-1908-4f71-ac76-17ab99462a09.jpg)

# What electronic components do I need to buy?
To assemble the PCB, it is necessary to buy some electro-mechanical components. To achieve a low cost of production of the robot, we decide to use parts available on sites like eBay and Aliexpress. But feel free to buy from other companies.

This step will be necessary to acquire the components in the bill of materials ([BOM](https://github.com/verlab/hero_common/blob/nodemcu/hero_resources/schematic/EAGLE/projects/hero_v2.6/board_2022-04-20/CAMOutputs/Assembly/board.txt)) and a PCB. To access the list of eletro-mechanical materials [click here](https://github.com/verlab/hero_common/blob/nodemcu/hero_resources/schematic/EAGLE/projects/hero_v2.6/board_2022-04-20/CAMOutputs/Assembly/board.txt). 

In this file, we can find specifications, quantities, and where each component will be placed.
Note that we have an optional built-in module for battery charging using IC TP4056, so if you want to build the board entirely, buy these components as well. Otherwise, you can just buy a TP4056 module and use the battery's auxiliary pin to recharge the robot.

The figure below shows the robot's two battery charging modes. In practice, we have chosen to use an array of TP4056 modules.
![hero_recharging](https://user-images.githubusercontent.com/14208261/164274742-652a9da4-3de6-439f-8d1e-a96ffc161cde.png)

# How to request a PCB manufacturing service?
For making the PCB, we chose to use [JLCPCB](https://jlcpcb.com). However, there are others, so feel free to choose. About the color of the PCB, we opted for the white color because it improves the brightness performance of the LEDs, but there are no restrictions on this.

Although we used some SMD components, we had no difficulty using the soldering iron to solder them. That way, a stencil board was not needed.

To start an order, simply download the [Gerber File](https://github.com/verlab/hero_common/blob/nodemcu/hero_resources/schematic/EAGLE/projects/hero_v2.6/board_2022-04-20.zip), and send it to the PCB manufacturing service of your choice. Just pay attention to these requirements:
- Finished Copper >= 1 oz;
- Min Hole Size: 0.3mm
- Min Track/Spacing: 6/6mil

Example using the JLCPCB manufacturing service.
![Screenshot from 2022-04-20 13-18-13](https://user-images.githubusercontent.com/14208261/164277947-3ef9de0e-b7b9-4c3a-8b72-91000c95bc08.png)


# How to assemble the PCB? (coming soon)
With the PCB and all components in hand, let's start assembling the robot's mainboard. 

Tip: Solder the smaller components first.





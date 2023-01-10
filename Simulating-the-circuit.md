## Simulating the Project 
We will use Modelsim-Altera to perform a functional simulation.

Start Modelsim and do File -> Change Directory

![image](https://user-images.githubusercontent.com/57900949/211616767-7f8b8a61-a00d-4de1-97c4-78c150c90243.png)

Select the simulation/modelsim directory that is inside your project directory.

![image](https://user-images.githubusercontent.com/57900949/211616819-97b03a14-a19e-43d4-a671-891a8d89952f.png)

File -> New -> Library

![image](https://user-images.githubusercontent.com/57900949/211616876-ecac154b-af40-446a-a3b7-7ba6a5e6f499.png)

Make a new library. Work is the default name and is fine.

![image](https://user-images.githubusercontent.com/57900949/211616926-209513e9-96c1-41df-8cd3-43120759e912.png)

Compile the counter_3bit.vho file. It will be in the work library when finished.

![image](https://user-images.githubusercontent.com/57900949/211617006-feb4ba19-cbce-4aad-a86b-c8e3cc4cfd00.png)

We need to create a testbench to use to simulate the project. This testbench is just a VHDL file. So create a new one, File -> New -> Source -> VHDL

![image](https://user-images.githubusercontent.com/57900949/211617058-fea4a585-a35d-4fbb-a018-5e90d9bccaff.png)


***

Now, we must compile this testbench into our work library. Same as before, pick Compile and select this file, here saved as test_counter_3bit.vhd.

![image](https://user-images.githubusercontent.com/57900949/211617157-8ca0332f-7aaa-4017-8776-33003b54b67f.png)

Now our work library should have two files in it.

![image](https://user-images.githubusercontent.com/57900949/211617194-fe709d83-9cf3-49da-af4f-45b324e45f5e.png)

Double-click on the testbench (test_counter_3bit) to start simulating. A number of windows will open. You can close the testbench text editor. The window should look something like this.

![image](https://user-images.githubusercontent.com/57900949/211617265-4f65f367-204a-4d40-9eac-c102c0fffbb4.png)

Open the wave window. View -> Wave
Then drag all the objects (button1, button4, led1, etc.) in the Objects window to the Wave window so that they will be plotted.

![image](https://user-images.githubusercontent.com/57900949/211617370-82f688c1-8dce-4049-9bdf-2f3b1965cc29.png)

Click the Run Simulation button to run the simulation for 100ps. This is going to be much too short, so change the length to 10000 ps and click run. You'll then have to play around with the zoom on the window to get it so that you can see the clock and the results.

![image](https://user-images.githubusercontent.com/57900949/211617472-88d0e75f-c545-4f62-ab95-efa9339839dc.png)

Reference

"Quartus/Modelsim Tutorial,"   Edg, Jan., 2011. https://edg.uchicago.edu/software/altera/quartus_tutorial/(accessed Jan. 10, 2023).
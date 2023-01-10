## Designing/Compiling the Project
After starting Quartus, do File -> New Project Wizard

![image](https://user-images.githubusercontent.com/57900949/211612323-a17f45ff-4c33-43d4-9e69-d5f3478ef8de.png)

Click Next

![image](https://user-images.githubusercontent.com/57900949/211612551-f67a6646-0218-4dc4-bbc0-95fe8794cdad.png)

Give your project a name and directory. Hint, don't start the name with a number.

![image](https://user-images.githubusercontent.com/57900949/211612679-9e95a5b7-1c62-4ff7-86ba-681a4ad049c2.png)

Click Next on the Add Files page

![image](https://user-images.githubusercontent.com/57900949/211612756-05710510-3040-42f8-9743-e49f92e554ed.png)

Choose the device on our board. Family: Max II, Device: EPM2210F324C3 and click FINISH.

![image](https://user-images.githubusercontent.com/57900949/211612819-745a56c5-e9c6-450a-8e58-337da6f56dcf.png)

File -> New and choose "Block Diagram/Schematic File" from the window that comes up.

![image](https://user-images.githubusercontent.com/57900949/211612901-4f07fc19-8da7-41b7-b9eb-dccbef50a062.png)

We need to place parts in our block diagram. Click the Symbol Tool (located next to the A in the top bar of the block diagram) to bring up the symbol window. Then find the required parts for the circuit and place them in your block diagram. Use the 'Orthogonal Node Tool' to connect the parts so that your block diagram looks the same as the one below.

![image](https://user-images.githubusercontent.com/57900949/211614503-44bbe148-f3b6-4363-b0f6-7976dc5c5805.png)


***

Later, we are going to use Modelsim to simulate our project. So we need to tell Quartus to generate the files needed by Modelsim. Go to Assignments -> Settings and select Modelsim-Altera in the Tool name field. Do not check the "Run gate-level simulation automatically after compilation" box.

![image](https://user-images.githubusercontent.com/57900949/211614616-0794ab9a-166f-4a30-a267-516a7e2def9f.png)

Finally, Compile the project (click the purple triangle).

Reference

"Quartus/Modelsim Tutorial,"   Edg, Jan., 2011. https://edg.uchicago.edu/software/altera/quartus_tutorial/(accessed Jan. 10, 2023).
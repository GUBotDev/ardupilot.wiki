Welcome to the ardupilot wiki!
## Setting Up our IDE
For us this was the hardest part. In the beginning our goal was to get Visual Studio(VS) to effectively work as our IDE.  In theory having the debugging and the other features of VS would have been nice, but in the end because of multiple issues, we ended up sticking to the basics and using **Notepad++**. To download Notepad++ visit this [link](https://notepad-plus-plus.org/download/v6.8.7.html/).  After opening Notepad++ for the first time, go to the **Language tab** and switch the language to **C++**. Next, under the **Encoding tab** select Encode in UTF-8.  Lastly, to edit the files press **File** open and select the file. 
## Modifying ArduCopter.pde
**-** _This section will cover the steps to add lidar variables and functions needed in ArduCopter.pde_

First, open ArduCopter.pde with Notepad++.  Scroll to the **// GCS** selection and look for **//SONAR**. Once there select and copy the //SONAR line and 4 lines under it.  Copy and paste these lines underneath the 4th line. Edit these lines to look as such. 
"ADD CODE BLOCK HERE"
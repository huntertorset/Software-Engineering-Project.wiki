Product Name: When To Fly  
Test Case Number: D-1-03  
Author: Larisa Fossum, Dylan McShane, Hunter Torset  
Name: "Is website finalized?”  

Purpose: When successful, this test demonstrates that there are two graphs representing the data: one graph with information of the cost of the flight on the left side, and the number of passengers traveling on the right side. These will correspond to the same quarter, year, and city chosen by the user. 

Precondition: The computer is turned on and has an active connection to a network. The Google Chrome Browser is installed on the computer.

Steps:  
1. Visit the github repository for the project: https://github.com/huntertorset/Software-Engineering-Project.git  
2. Click on the button marked "Download zip" located in the bottom right corner of the repository page.  
3. Unzip the file, 'Software-Engineering-Project-master.zip' downloaded in the previous step at a location of your choice. In the remainder of this test suite, the chosen location shall be referred to as ~.   
4. Open the Google Chrome Browser.  
5. Open the file titled index.html in Google Chrome from the zip file.

Postcondition: The browser displays a website with a title, information paragraph, two graphs (one with info about flight costs, the other with passengers traveling), and a selection of 15 cities to choose from. All of the city buttons work and the graph will change to represent the data. The year buttons will change, and are only active for the years in which data is available. If any bar does not appear, there is no data for that quarter available from the source. 
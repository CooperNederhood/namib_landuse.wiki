# Goals: 
* Clone the project into our personal google drive
* Create a link from the shared data to our personal version of the project repo on google drive
* Run basic visualization scripts from the cloned project repository
* Run the first-pass viz tool

# Necessary prep beforehand
* Setup a github account at (https://github.com/). Just a free personal account. Email me (cooper) your username and I will invite you to the project
* If you don't have one already, get a gmail account so we can use google drive and google colab to share files and run code, initially. Email Cooper so he has your gmail and I'll share the data with you
* Take a look at our project page: https://github.com/CooperNederhood/namib_landuse

# Instructions:
1. Locate the shared google drive "Namibia_land_use"
2. In the folder, there is file "Initial_setup_script.ipynb". Open it using Google Colaboratory. This will download the code that is currently on the project's GitHub repository and put it on a nice convenient folder in your Google Drive so you can access it. Do this by simply running the code blocks in "Initial_setup_script.ipynb" via "shift+enter". If you're interested about learning more about Colab (it's a great resource), there is lots of info online but here's one tutorial to start (https://www.tutorialspoint.com/google_colab/google_colab_introduction.htm)
3. The other file in the shared drive is a folder called "data". The files are relatively big, so rather than make a ton of copies we'll just create a link between this shared data and the folder in your personal Google Drive where we just put the project code. Do this by right-clicking on the "data" folder and selecting "Add Shortcut to Drive". Then, navigate to "My Drive" >> "namib_landuse" and then click "add shortcut". If you don't see the folder "namib_landuse" then something went wrong in step 2.
4. Exit the shared repo and go to "My Drive" >> "namib_landuse". This is the folder you setup in steps 2 and 3. You should see a folder called "notebooks". In that folder, open "0_test_viz.ipynb". This is a basic notebook to visualize some data, just to make sure things are working okay. Run this and you should get a simple visualization. This uses GeoPandas, which is a core tool we'll use. For more info see the GeoPandas documentation at (https://geopandas.org/data_structures.html)
5. Next, in the same "notebooks" folder open the "Visualization_tool.ipynb" notebook and run that. This runs the current prototype tool that we'll be further developing. 

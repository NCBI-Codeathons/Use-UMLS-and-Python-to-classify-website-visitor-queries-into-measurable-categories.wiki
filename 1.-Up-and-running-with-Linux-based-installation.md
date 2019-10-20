One way to get this web app going... Written by a beginner, for other beginners. Experts can ignore this. I did these things; not sure if every beginner will have to or not. Anaconda is more than you need, but would assist in editing the Python. - Dan

Install Linux. These instructions are based on using Ubuntu 18.04. I created a VM.<br>
sudo apt-get update

Install Python. 

What I know how to do - install Anaconda-Distribution (includes Pandas, matplotlib, Flask, etc.), https://www.anaconda.com/distribution/#download-section
Open Terminal and go to Downloads
Follow the instructions at https://docs.anaconda.com/anaconda/install/linux/, but use the downloaded file's name

To start Anaconda Navigator, I have needed to run this from Terminal every time I log in:<br>
source ~/anaconda3/bin/activate root<br>
anaconda-navigator

I tried to set up an icon to click in the GUI. Imperfect solution: https://stackoverflow.com/questions/51691898/how-to-create-a-desktop-entry-for-anaconda-on-ubuntu-17-10

Install Python package, https://anaconda.org/anaconda/virtualenv<br>
conda install -c anaconda virtualenv

I created a Projects directory inside my user name directory, on the same level as Downloads, Documents, etc., and went into Projects.

Install git and clone the repo:<br>
sudo apt-get install git-core

Bring the repo down, <br>
git clone git://github.com/NCBI-Codeathons/Use-UMLS-and-Python-to-classify-website-visitor-queries-into-measurable-categories

Install Java JDK. (I found https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-ubuntu-18-04)<br>
java -version to see if it's already installed. If needed, <br>
sudo apt update<br>
There are several options. I used:<br>
sudo apt install default-jdk<br>
Verify that the java compiler is there:<br>
javac -version

Go into the repo.

May or may not be needed: chmod +x build.sh

./build.sh

cd Projects/Use-UMLS-and-Python-to-classify-website-visitor-queries-into-measurable-categories

Set UMLS_EMAIL environment variables (documentation at https://help.ubuntu.com/community/EnvironmentVariables; this should probably be set permanently using a different method than this):<br>
export UMLS_EMAIL=YourRegisteredUmlsEmailAddress<br>
export UMLS_USERNAME=YourRegisteredUmlsUserName<br>
export UMLS_PASSWORD=YourRegisteredUmlsPwd

./run_backend_locally.sh

In your browser go to http://localhost:8080/

You can update the "home page" by editing backend/templates/index.html
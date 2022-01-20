# Welcome to the CodingTool wiki!

The CodingTool is a GUI developed by Hadas and Ido Abraham supervised by Omer Sabary and Eitan Yaakobi from the Technion - Israel Institute of Technology, in order to provide the ultimate environment for testing and exploring multiple algorithms of data encoding and decoding.

The GUI of the tool was developed with PyQt5, PySide2.

# Running The App

First, install python 3.8.6. This is the version best compatible with some of the other libraries we use.

Install the following (pip install):

* PyQt5
* PySide2

Compile the Clustering-Correcting-Code algorithm:

the CCC algorithm is a .cpp file so in order to compile it you need to run the following lines : 

    g++ -std=c++0x -O3 -g3 -c -fmessage-length=0 -o "SourceCode\main.o" "SourceCode\main.cpp" 
    g++ -o CCC.exe "SourceCode\main.o"

this is the path you need to be on in order to compile it:

algorithms\clustering-correcting-codes-master

for your convenience this there is a **compile.bat** file that runs those commands (relevant for windows users).

Then run the app:

    python main.py
or

    python3 main.py

**Notice**: the project needs to be saved or run on a path **without spaces**
# Project Hierarchy

* 📂algorithms 
> * 🐍 deletions_reconstruction.py
> * 🐍 insertions_reconstruction.py
> * 🐍 knuth.py
> * 🐍 ShiftedVTCode.py
> * 🐍 test_encoder_decoder.py
> * 🐍 test_insertion_deletion.py
> * 🐍 utils.py
> * 📂clustering-correcting-codes-master
> > * ▶️ main.exe 
* 🐍 main.py
* 🐍 ui_main.py
* 🐍 ui_splash_screen.py
* 🐍 resource_rc.py
* 📄 ui_main.ui
* 📄 splash_screen.ui
* 📄 resources.qrc
* 📄 colors.txt
* 📄 decoding_results_after_clustring.txt
* 📄 results_after_decoding.txt
* 📄 results_after_encoding.txt
* 📄 results_before_encoding.txt
* 📄 status_after_errors_simulations.txt
* 📄 status_after_fix_errors.txt
* 📄 status_to_fix_errors_output.txt
* 📄 test_file_updated.txt
* 🖼️ info2.png
* 🖼️ note4.png
* 🖼️ note5.png

**Notice:**

* The algorithms folder includes all the necessary files to support the 3 algorithms in the project (from their repo)
* The project provides test and output results files example for the CCC algorithm
* The rest of the files are python code files of the app, and a .ui file compatible with Qt Designer.
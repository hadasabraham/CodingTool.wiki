# How To Add New Algorithm To The Tool

### requirements for the algorithm implementation

here are some requirements for every algorithm implementation in order to add it to the coding tool:

1. Don't do prints in your code - but raise an exception so the tool could catch and handle accordingly
2. Write a function to validate the inputs value of the algorithm, encoding and decoding, this is the structure the coding tool is built on and it creates consistency for all the algorithms.
3. If the input validation fail open a msg_error window so the user could change the values.
example of validation function: 

def input_validation_decode_SVTC(self):

            word_decode = self.ui.shifted_text_decode.toPlainText().strip()
            if word_decode == "":
                self.error_msg.setText(
                    "please insert input for the algorithm")
                self.error_msg.exec_()
                return`
            if not self.input_validation_SVTC():
                self.error_msg.setText("c must be smaller than n+1")
                self.error_msg.exec_()
                return
            else:
                self.runSVTCdecode()`


4. After finish levels 2&3, write the run function of the decoding or encoding
5. keep the names of the functions and values consistent for example : 
   " input_validstion_encode_<algorithm name> "
   " run<algorithm name>encode "


### Adding algorithm to the coding tool:

here are some instructions in order to add algorithm to the coding tool:

1. Add new tab for the algorithm in the file ui_main , a convenient way is to do this on QT designer,  
design the tab according to the algorithm requirements and always keep in mind that it need to be user friendly. the algorithms that are already there supplys multiple tab designs /
2. Every object in the gui has a unique name, it is necessary in order to connect those object with the algorithm in python- so name every object 
3. Add to every algorithm tab link to its git-repo and a link to the wiki-repo (how-to guide)
4. Continue to 3 - write a new wiki page to the algorithm to explain the users how to use the new algorithm in the tool. any picture you need to add in order to write the how to guide, upload to the **pict** directory. 
5. After finishing/ updating the ui_main.ui ,generate a .py file from it. in order to do this just write the following line : 

        `pyside2-uic ui_main.ui -o ui_main.py`
 
notice: you may need to change 1 import in the ui_main.py after the generate to the following line 

        `import resource_rc`

6. connect the action boutons you created to the corresponding validation function (in main.py), for example: 

        self.ui.balanced_knuth_encode_button.clicked.connect(self.input_validation_encode_BCK)
        self.ui.balanced_decode_button.clicked.connect(self.input_validation_decode_BCK)

7. in order to extract to file the output of the algorithm, when set the **self.text_to_extract_file** and **self.name_of_file_to_extract** parameters in the run function of the algorithm (encode and decode): 
       
        self.text_to_extract_file = str(encode_vec)
        self.name_of_file_to_extract = "bck_decode_output"
8. connect the **extract to file** buttons you created to the **self.extract_to_file** function for example: 

        self.ui.bck_to_file_button.clicked.connect(
            self.extract_to_file)
        self.ui.bck_to_file_button_2.clicked.connect(
            self.extract_to_file)
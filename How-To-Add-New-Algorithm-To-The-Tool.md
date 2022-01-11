# How To Add New Algorithm To The Tool

here are some requirements for every algorithm implementation in order to add it to the coding tool: 
1. don't do prints in your code - but raise an exception so the tool could catch and handle accordingly
2. write a function to validate the inputs value of the algorithm, encoding and decoding, this is the structure the coding tool is built on and it creates consistency for all the algorithms.
3. if the input validation fail open a msg_error window so the user could change the values.
example of validation function: 

    def input_validation_decode_SVTC(self):
            word_decode = self.ui.shifted_text_decode.toPlainText().strip()
            if word_decode == "":
                self.error_msg.setText(
                    "please insert input for the algorithm")
                self.error_msg.exec_()
                return
            if not self.input_validation_SVTC():
                self.error_msg.setText("c must be smaller than n+1")
                self.error_msg.exec_()
                return
            else:
                self.runSVTCdecode()


4. after finish levels 2&3, write the run function of the decoding or encoding
5. keep the names of the functions and values consistent for example : 
   " input_validstion_encode_<algorithm name> "
   " run<algorithm name>encode "





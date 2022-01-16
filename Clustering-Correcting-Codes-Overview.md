# ClusteringCorrectingCodes

![](https://github.com/hadasabraham/CodingTool/blob/main/pict/ccc1.png)

## Generate input

The algorithm has a generate tool that generates tests files 

To set **the Strands No., and strands_data_length** values, simply type the desired values in the corresponding text boxes.

For your convenience, each text box has two arrow buttons that increase the value set in it by 1.

![](https://github.com/hadasabraham/CodingTool/blob/main/pict/ccc9.png)

To set a file for the test file, click on the Browse button and the file path will be shown on the edit line:

![](https://github.com/hadasabraham/CodingTool/blob/main/pict/ccc10.png)

Eventually, simply click on the **Generate button**

![](https://github.com/hadasabraham/CodingTool/blob/main/pict/ccc11.png)

## Algorithm input

The Encode and Decode algorithms will run only when a correct input is inserted.
An incorrect input will raise an error msg window.
there are 6 parameters that need to be set in order to run the algorithms.
Every parameter has a tooltip that explains its meaning.

To set **the rho, tao, and strands_data_length** values, simply type the desired values in the corresponding text boxes.

For your convenience, each text box has two arrow buttons that increase the value set in it by 1.

![](https://github.com/hadasabraham/CodingTool/blob/main/pict/ccc2.png)

To set **the brute_force** value, simply choose it from the options list, this field denoting whether we're using brute force manner in the encoding algorithm.

![](https://github.com/hadasabraham/CodingTool/blob/main/pict/ccc3.png)

To set **the Encode/Decode** value, simply choose it from the options list:

![](https://github.com/hadasabraham/CodingTool/blob/main/pict/ccc4.png)

The Gui will run only when an input file is chosen.

To load input file and set output file, click on the Browse buttons accordingly:

![](https://github.com/hadasabraham/CodingTool/blob/main/pict/ccc5.png)

And choose your file in the file selection dialog.

![](https://github.com/hadasabraham/CodingTool/blob/main/pict/ccc6.png)

the file path will be shown on the edit line

![](https://github.com/hadasabraham/CodingTool/blob/main/pict/ccc7.png)

Eventually, simply click on the **Run button**

![](https://github.com/hadasabraham/CodingTool/blob/main/pict/ccc8.png)

## Algorithm output

**Notice:** 
* the output files will be created in the current folder of the project
* the output files includes the encoding and decoding results as one process 

there are 6 output files:

**results_before_encoding.txt** - the strands before the encoding algorithm (sorted by the index of the strand).

**results_after_encoding.txt** - the strands after the encoding algorithm (sorted by the index of the strand).

**results_after_decoding.txt** - the strands after the activating decoding algorithm straight after encoding (without error simulation, clustering, and error correction).

**status_after_errors_simulations.txt** - after the encoding algorithm, we perform error simulations on the strands (duplicate each strand, insert different errors to each copy).

**status_after_fix_errors.txt** - the clusters situation after we've performed the identification algorithim and the error correction algorithm.

**status_to_fix_errors_output.txt** - the majority vector from each cluster. (we go through all the vectors in a cluster, bit by bit, and we create a majority vector whose bits are the most common bits from all the vectors in the cluster) e.g :

cluster 1 1000, 1011, 1000

cluster 2 1111, 1001, 1100

majority vector for cluster 1: 1000 majority vector for cluster 2: 1101

** under certain circumstances we aspire that status_to_fix_errors_output.txt would be equal to results_after_decoding.txt, though it's not certain for it to happen and it depends on the data the program receives.
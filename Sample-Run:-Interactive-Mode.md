# Sample Run: Interactive Mode
Running Java files require using the JVM (Java Virtual Machine). The most common way to run JAR files uses the following commands in the command line:

`java -jar <jar-file-name>.jar <arguments>`

The jar-file-name for this program will be stability.jar. There are several arguments for stability.jar. For the interactive mode, here is the following to command to run:

`java -jar stability.jar interactive`

If you want to use the other mode please visit [Input Mode](https://github.com/juliomarcopineda/peptide-serum-stability/wiki/Input-Mode).

## Linux
### Setting up peptide
* For this part of the guide, we will save stability.jar in `~/test`

![](https://github.com/juliomarcopineda/peptide-serum-stability/blob/master/wikiImages/pwd.png)

* Enter the following command: `java -jar stability.jar interactive`

![](https://github.com/juliomarcopineda/peptide-serum-stability/blob/master/wikiImages/interactive_start.png)

* Input the desired peptide sequence. For this guide, we will use a cyclic peptide with a disulfide linker:
**CGYEQDPWGVRYWYGCkkk(K-Biotin)**

Note that the program uses the character `B` for Biotin

![](https://github.com/juliomarcopineda/peptide-serum-stability/blob/master/wikiImages/input_sequence.png)

* The program needs to know where the linker is connected to the peptide to form the cyclic connection. For our test peptide, the connection is in the 1st and 16th position. The program uses 0-index, thus we enter index 0 and index 15.
* The program expects a list of the indices delimited by a comma. Thus, we enter `0,15`

![](https://github.com/juliomarcopineda/peptide-serum-stability/blob/master/wikiImages/connections.png)

### (C)ompare
This command of peptide-serum-stability allows you to enter mass spectrometry data and a threshold to determine the possible fragments in a serum stability study.

* Enter the letter `C`. The program will now wait for mass spectrometry data input.

![](https://github.com/juliomarcopineda/peptide-serum-stability/blob/master/wikiImages/start_C.png)







## Windows


## Mac
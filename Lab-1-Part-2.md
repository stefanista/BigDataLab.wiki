Name: Stephanie Retzke

Class ID: 10

Lab ID: 2

email: smrhfb@mail.umkc.edu

***
Name: Shaun Boerner

Class ID: 1

Lab ID: 2

email: smbdm6@mail.umkc.edu

# Counting and Summing

## Objective
Create a MapReduce job that counts the number of instances of words in multiple files and then outputs the average appearances of the words.

## Features
Takes input in a text format and then outputs in a text format a list of words based on the input associations applied. The input is structured as an assortment of words that are then counted.

### The main method for the program.
The main method of the program mainly makes the proper calls to the mapper and then the reducer and sets up all the dependencies.


![](https://github.com/stefanista/BigDataLab/blob/master/Captures/Lab1Pt.2/Capture.PNG?raw=true)

### The mapper for the program.
The mapper is setting up key value pairs to a set of intermediate pairs.


![](https://github.com/stefanista/BigDataLab/blob/master/Captures/Lab1Pt.2/Capture3.PNG?raw=true)

### The first reducer for the program.
This reducer sums up all of the number of values for each word that there is.

![](https://github.com/stefanista/BigDataLab/blob/master/Captures/Lab1Pt.2/Capture2.PNG?raw=true)

### The second reducer for the program.
This reducer averages the sums for the values.

![](https://github.com/stefanista/BigDataLab/blob/master/Captures/Lab1Pt.2/Capture4.PNG?raw=true)

### Input and Output of the program.

Input
![](https://github.com/stefanista/BigDataLab/blob/master/Lab1Pt.2/Capture6.PNG?raw=true)

Output

![](https://github.com/stefanista/BigDataLab/blob/master/Lab1Pt.2/Capture5.PNG?raw=true)
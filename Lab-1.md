Name: Stephanie Retzke

Class ID: 10

Lab ID: 2

email: smrhfb@mail.umkc.edu

***
Name: Shaun Boerner

Class ID: 1

Lab ID: 2

email: smbdm6@mail.umkc.edu

# MapReduce Finding Facebook Common Friends

## Objective
Create a MapReduce job that takes a list of associations and then finds which ones are in common within the keys.

## Features
Takes input in a text format and then outputs in a text format a list of linked associations based on the input associations applied. The input is structured as the key and then an arrow pointing to the associated values.

### The main method for the program.
The main method of the program mainly makes the proper calls to the mapper and then the reducer and sets up all the dependencies.


![](https://github.com/stefanista/BigDataLab/blob/master/Captures/Lab1Pt.1/LabCap4.PNG?raw=true)

### The mapper for the program.
The mapper is setting up key value pairs to a set of intermediate pairs.


![](https://github.com/stefanista/BigDataLab/blob/master/Captures/Lab1Pt.1/LabCap3.PNG?raw=true)

### The reducer for the program.
The reducer finds like keys and then compares in those keys whether or not two values match and then keeps only the ones that match to be displayed.

![](https://github.com/stefanista/BigDataLab/blob/master/Captures/Lab1Pt.1/Lab1Cap2.PNG?raw=true)

### The input and the output of the program.

<img src="https://github.com/stefanista/BigDataLab/blob/master/Captures/Lab1Pt.1/Lab1Cap.PNG?raw=true" alt="output" width="1280" height="400">
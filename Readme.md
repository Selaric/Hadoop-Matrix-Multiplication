# Distributed Sparse Matrix Multiplication Using Hadoop MapReduce

## Overview
This project implements large-scale matrix multiplication using the Hadoop MapReduce programming model. The system processes sparse matrices stored as text input and computes the product using distributed computation.

The implementation follows a WordCount-style MapReduce workflow:
Map → Shuffle → Reduce.

## Technologies Used
- Java
- Hadoop MapReduce
- HDFS
- Linux / Windows Hadoop Environment

## Input Format
Matrices are provided as:

M row column value
N row column value

Example:

M 0 0 887
M 0 1 723
N 1 0 10

## Execution

Compile:

javac -classpath `hadoop classpath` MatrixMultiply.java

Create jar:

jar cf MatrixMultiply.jar *.class

Run:

hadoop jar MatrixMultiply.jar MatrixMultiply input output

## Output Format

(row,column) value

Example:

(0,0) 14523

## Features
- Distributed matrix multiplication
- Sparse matrix support
- Hadoop WordCount-style architecture

## Author
Selase Doku
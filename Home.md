Welcome to the WeblogChallenge wiki!

###README by Nicholas Ling:
>NOTE: The current code could only be run in the spark shell. I did some test with different samples on shell. However, because of time limitation, I have to give up committing the unit test. I refer to the website, there's a test framework for spark - "https://github.com/holdenk/spark-testing-base". I think it works and could make regression testing every time.

1. unzip and change the data filename to raw.txt(it seems unnecessary to unzip the file).
2. move the data file to the home directory of spark.
3. open the spark shell.
4. copy the content from sessionization.scala to spark shell.
5. execute it then you could get the answers.


There're some test cases I've made:

1. upset the order of the dataset;
2. pickup some lines with the same client ip, and modify the request time in order to test sessionized results.

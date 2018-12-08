Name: Stephanie Retzke

Class ID: 10

Part 3: Spark Twitter Streaming and Word Count

There are two parts, the “Streamer” in my HttpStuff file and the “Word Count” in my Lab4 file. The first step is to set up the connection in the Streamer.

![](https://github.com/stefanista/BigDataLab/blob/master/Lab4/screenshots/a.png)
 
Once a connection has been established. 

![](https://github.com/stefanista/BigDataLab/blob/master/Lab4/screenshots/b.png) 

It is time to gather the tweets. This is done in the get_tweets function.

![](https://github.com/stefanista/BigDataLab/blob/master/Lab4/screenshots/c.png)
 
Twitter is queried for tweets that are in English and in the US. Then the streamed tweets are placed in response and that is returned.

![](https://github.com/stefanista/BigDataLab/blob/master/Lab4/screenshots/d.png)
 
With “response” in “resp”, it is passed to the send_tweets_to_spark function. This function will send the response to the word count after processing the tweet.
First it iterates through the tweets and gets the text from the tweet. This is stored in “tweet_text”. 

![](https://github.com/stefanista/BigDataLab/blob/master/Lab4/screenshots/e.png)
 
The text is printed to the screen. This helps with debugging. Then the tweet_text is cast to bytes and sent to the Word Count.

![](https://github.com/stefanista/BigDataLab/blob/master/Lab4/screenshots/f.png)
 
The output:

![](https://github.com/stefanista/BigDataLab/blob/master/Lab4/screenshots/g.png)
 
Within the Word Count, the tweet text stream is gathered in “datastream”. 

![](https://github.com/stefanista/BigDataLab/blob/master/Lab4/screenshots/h.png) 

The words in the tweet are separated, set as the keys, and then mapped to the value 1.

![](https://github.com/stefanista/BigDataLab/blob/master/Lab4/screenshots/i.png)
 
Now that all of the words have been set as keys with their values. The keys are reduced and the values are added together to get the count of each word. This is then printed to the console.

![](https://github.com/stefanista/BigDataLab/blob/master/Lab4/screenshots/j.png)
 
The output:
 
![](https://github.com/stefanista/BigDataLab/blob/master/Lab4/screenshots/k.png)


Resources:

https://www.toptal.com/apache/apache-spark-streaming-twitter

https://www.hugopicado.com/2016/09/17/spark-stateful-streaming-with-python.html

https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html

https://stackoverflow.com/questions/47726552/python-send-integer-or-string-to-spark-streaming
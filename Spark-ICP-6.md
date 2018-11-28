Name: Stephanie Retzke

Id: 10
_________________________________________________________________________________________________________________________

### Create Graph
Create the vertices dataframe from a file and name the dataframe vertG. Then create the edges dataframe from a file, and name it edG.
![](https://github.com/stefanista/BigDataLab/blob/master/SparkICP6/Screenshots/dfVerticesEdges.JPG)
Lastly these vertices and edges dataframes are used to create a Graphframe called icp6Graph.
![](https://github.com/stefanista/BigDataLab/blob/master/SparkICP6/Screenshots/createGraph.JPG)

### Breadth First Search
I run the breadth first search algorithm over the graph by calling bfs. I have to give it a place to start from, so it starts from where Issue = Other. Then it traverses the graph finding where id < 48032.
![](https://github.com/stefanista/BigDataLab/blob/master/SparkICP6/Screenshots/bfs.JPG)
![](https://github.com/stefanista/BigDataLab/blob/master/SparkICP6/Screenshots/bfsOutput.JPG)

### Page Rank
I run the page rank algorithm over the graph by calling pageRank on it. The probabilities for the nodes are set as 0.15.
![](https://github.com/stefanista/BigDataLab/blob/master/SparkICP6/Screenshots/pageRank.JPG)

From the vertices, the page rank is selected.

![](https://github.com/stefanista/BigDataLab/blob/master/SparkICP6/Screenshots/pageRankOutput1.JPG)

From the edges, the weight is selected.

![](https://github.com/stefanista/BigDataLab/blob/master/SparkICP6/Screenshots/pageRankOutput2.JPG)

### Triangle Count
I run the triangle count algorithm over the graph by calling triangleCount on the graph. The count representing the sub-graphs is then displayed.
![](https://github.com/stefanista/BigDataLab/blob/master/SparkICP6/Screenshots/triangleCount.JPG)
![](https://github.com/stefanista/BigDataLab/blob/master/SparkICP6/Screenshots/triangleCountOutput.JPG)

### Save Graph
You cannot save a graph directly. Instead you save the dataframes that comprise the graph. So, you save the vertices dataframe and the edges dataframe as their separate parquet files. Then later, you just need to load these two dataframes from their parquet files and use them to recreate the graph.
![](https://github.com/stefanista/BigDataLab/blob/master/SparkICP6/Screenshots/saveGraph.JPG)
![](https://github.com/stefanista/BigDataLab/blob/master/SparkICP6/Screenshots/saveGraphOutput.JPG)
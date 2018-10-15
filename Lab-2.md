## Hadoop Big Data Lab 2
Written By: Stephanie Retzke

Class ID: 10

### Part 1 Hive
create table heroes (id STRING, name STRING, gender STRING, Eyecolor STRING, Race STRING, Haircolor STRING, height INT, Publisher STRING, Skincolor STRING, Alignment STRING, Weight INT) row format delimited fields terminated by ',' stored as textfile;
 
![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/a.png)

load data local inpath '/home/cloudera/Downloads/heroes_information.csv' into table heroes;

![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/b.png)
 
What heroes do the Publishers own?
Select name, Publisher from heroes group by Publisher,name;
 
![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/c.png)

![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/d.png)
 
Who were the tallest female super heroes?
Select name,Height from heroes where Gender = 'Female' order by Height DESC;
 
![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/e.png)

![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/f.png)
 
What kind of heroes did each publisher have?
Select name, Alignment, Publisher from heroes group by Alignment,name,Publisher order by Publisher;
 
![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/g.png)

![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/h.png)
 
Who were the Top 10 shortest heroes?
Select name, Gender, Height from heroes order by Height limit 10;
 
![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/i.png)

![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/j.png)
 
Who were the smallest heroes? Limit them to be shorter than 100.
Select name, Race, Height from heroes where Height > 100 order by Height ASC;

![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/k.png)

![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/l.png)
 
 
### Part 2 Solr
solrctl config --create hero_config predefinedTemplate -p immutable=false

solrctl instancedir --generate $HOME/hero_config

solrctl collection --create heroNew -c hero_config
Then online I went to documents and added the csv file.

![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/m.png)
 
Select books about war
 
![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/n.png)

![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/o.png) 

Sort the movies by popularity, most popular first
 
![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/p.png)

![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/q.png)
 
Get the least popular media, only up to a rating of 3
 
![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/r.png)

![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/s.png) 

Find media with the words “a” and “fire” in them.

![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/t.png)
 
Find media with words that begin with fan.

![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/u.png)
 
### Part 3 Cassandra
How I understood the Spotify Use Case was that Cassandra is used to give users a quicker response to all of their requests.

create keyspace spot with replication={'class':'SimpleStrategy', 'replication_factor':1};
use spot;
 
![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/v.png)

create table spotify(id varchar,name varchar,artists varchar,danceability double,energy double,key double,loudness double,mode double,speechiness double,acousticness double,instrumentalness double,liveness double,valence double,tempo double,duration_ms double,time_signature double, PRIMARY KEY(id));
 
![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/w.png)

COPY spotify (id, name, artists, danceability, energy, key, loudness, mode, speechiness, acousticness, instrumentalness, liveness, valence, tempo, duration_ms, time_signature) from 'C:\Users\steph\Downloads\featuresdf.csv' WITH DELIMITER=',' AND HEADER=TRUE;
 
![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/x.png)

The user wants to listen to Ed Sheeran songs.
select name, artists from spotify where artists = 'Ed Sheeran' allow filtering;
 
![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/y.png)

The user prefers longer songs.
select name, artists, duration_ms from spotify where duration_ms > 200000 allow filtering;
 
![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/z.png)

The user likes to listen to quieter music.
select name, artists, loudness, liveness from spotify where loudness < -5 and liveness < 0.1 allow filtering;
 
![](https://github.com/stefanista/BigDataLab/blob/master/bigDataLab2/last.png)


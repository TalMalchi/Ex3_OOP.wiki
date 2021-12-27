As this is the second implementation (in Python) of these algorithms we have made after the previous assignment in Java, the next logical step would be to compare the two program and their performances. The comparison between the two implementations has been done on four algorithms: Load & Save, Shortest Path, Center Point and TSP. these four algorithms were run on four different graphs (containing 48, 1,000, 10,000, 100,000 vertices respectively). For the sake of the comparison, the same input (different for each algorithm) was given to all algorithms on both implementations (the input nodes can be seen in brackets in the tables below). All runtimes are in seconds, unless specified otherwise.

#### The tests have been made on a PC with the following characteristics::
* RAM Memory: 16.0 GB 3200 MHz
* Processor: Intel(R) Core(TM) i7-9700K CPU @ 3.60GHz
* System: windows 10 pro, version: 21H1, OS build: 19043.1415
* System type: 64-bit 


### A5 (48 Vertices)
|Implementation          | Load & Save            | Shortest_Path(2,30)    |  Center            | TSP (1,10,11,20,13)|
| ---------------------- | ---------------------- | ---------------------- | --------------     | ------------------ |
|Java                    | 0.112                  | 0.096                  | 0.105              | 0.1                |              
|Python                  | 0.0914                 | 0.02                   | 0.094              | 0.022              |


### 1000 Vertices
|Implementation          | Load & Save             | Shortest_Path(31,8,2,6) |  Center            | TSP (33,675,123,7,654,677)|                
| ---------------------- | ----------------------  | ----------------------  | --------------     | ------------------       |
|Java                    | 0.3                     | 0.222                   | 2.09               | 0.344                    |              
|Python                  | 0.024                   | 0.623                   | 10 min 1 sec       | 5.837                    |              
     

### 10,000 Vertices
|Implementation          | Load & Save            | Shortest_Path (31,8,2,6)|  Center            | TSP (33,675,123,7,654,677) |
| ---------------------- | ---------------------- | ----------------------  | --------------     | ------------------        |
|Java                    | 1.139                  | 0.987                   | 27 min 34 sec      | 4.747                     |              
|Python                  | 0.389                  | 1 min 39 sec            | Timeout            | 13 min 53 sec             |
 

### 100,000 Vertices
|Implementation          | Load & Save            | Shortest_Path (31,8,2,6)|  Center            | TSP (33,675,123,7,654,677) |
| ---------------------- | ---------------------- | ---------------------- | --------------      | ------------------         |
|Java                    | 15.157                 | 71                     | Timeout             | 21 min, 31 sec             |              
|Python                  |7.184                   | Timeout                | Timeout             | Timeout                    |

In general, we can surmise that despite its simplicity in terms of amount of code, Python has turned out to be much less time efficient than Java.<br>
This can be perfectly seen if one were to plot a line graph to symbolize the data. For example below we have plotted the line graphs for Java and Python algorithms on the 1000 Nodes graph. At first glance, they seem very similar, but if only we were to look at the axis scale, we can see right away that it is in no way so. The Python algorithms run much slower than the ones in Java.<br>
<img src="https://github.com/TalMalchi/Ex3_OOP/blob/main/tests/Screenshot_2.png" width="600">
<img src="https://github.com/TalMalchi/Ex3_OOP/blob/main/tests/Screenshot_3.png" width="600">
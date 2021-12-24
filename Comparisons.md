**_In this part we were required to make a comparison of running time of 4 different algorithms - Load & save, shortest_path, centerPoint and TSP.
The comparison will be on 4 different directed weighted grapha (1000, 10000, 100000, A5.json) between 2 implementations: our implementation in Python and our implementation in java._ _**

#### Tested on:
* RAM Memory: 16.0 GB
* Processor: Intel(R) Core(TM) i7-9700K CPU @ 3.60GHz
* System: windows 10 pro, version: 21H1, OS build: 19043.1415
* System type: 64-bit 

### 1000 Nodes

|Implementation          | Load &save              | Shortest_Path(31,8,2,6) |  Center           | TSP(33,675,123,7,654,677)                
| ---------------------- | ----------------------  | ---------------------- | --------------     | ------------------       |
|Java                    | 0.3                     | 0.222                  | 2.09               | 0.344                    |              
|Python                  | 0.024                   | 0.623                  | --                 | --                        |              
     

### 10,000 Nodes
|Implementation          | Load &save             | Shortest_Path (31,8,2,6)|  Center            | TSP(33,675,123,7,654,677) |
| ---------------------- | ---------------------- | ----------------------  | --------------     | ------------------ |
|Java                    | 1.139                  | 0.987                   | 27 min,34 sec      | 4.747             |              
|Python                  | 0.389                  | 1 min 39 sec            | --                 | --                 |
 
### 100,000 Nodes
|Implementation          | Load &save             | Shortest_Path (31,8,2,6)|  Center            | TSP(33,675,123,7,654,677)  |
| ---------------------- | ---------------------- | ---------------------- | --------------     | ------------------ |
|Java                    | 15.157                 | 71                     | TimeOut            | 21 min, 31 sec     |              
|Python                  |7.184                   | 0.996                  | ---                | ---                |

### A5.json
|Implementation          | Load &save             | Shortest_Path(2,30)    |  Center            | TSP (1,10,11,20,13)|
| ---------------------- | ---------------------- | ---------------------- | --------------     | ------------------ |
|Java                    | 0.112                  | 0.096                  | 0.105              | 0.1                |              
|Python                  | 0.0914                 | 0.02                   | 0.094              | 0.022              |



# LIMA Data structures

The results of the different steps of the process are stored in four graphs: the Analysis Graph, the PoS Graph, the Dependency Graph and the Annotation graph. They are built during the analysis and are shared via the AnalysisContent class. The nodes in the graphs are identified with a number which corresponds to there position. To improve the readability, all of them begin with the node 0 and end with the node 1. 

## Analysis Graph
Each node of this graph represents a token, their number is associated with their position in the sentence and they are linked if they are linked with their neighbors. If Lima detects an idioms it will add a node with the linked words and will add edges in the graph to connect it with the words before and after. This is done to create different alternatives paths before choosing the best one.

**Example:**
```                        
                            Les chats de Jean-Pierre sont marrons.
                                          ⇓
    ()⁰⎯>(Les)²⎯>(chats)³⎯>(de)⁴⎯>(Jean)⁵⎯>(-)⁶⎯>(Pierre)⁷⎯>(sont)⁸⎯>(marrons)⁹⎯>(.)¹⁰⎯>()¹
                               \__________(Jean-Pierre)¹¹_________⮭
```
## PoS Graph (Part of Speech Graph)
The PoS Graph corresponds to a graph with the most likely path of the Analysis Graph which is determined in the PoS Tagging step of the analysis. Also the words are replaced with the associated lemma in the dictionary.

**Example:**
```                        
                            Les chats de Jean-Pierre sont marrons.
                                          ⇓
           ()⁰⎯>(Le)²⎯>(chat)³⎯>(de)⁴⎯>(Jean-Pierre)⁵⎯>(être)⁶⎯>(marron)⁷⎯>(.)⁸⎯>()¹
```
## Dependency Graph
Each node of this graph represents a node in the PoS Graph but without its content. The edges represent the syntactic dependency between the words in the sentence.

**Example:**
```                        
                         Les chats de Jean-Pierre sont marrons.
                                          ⇓
                     ()⁰  ()²⎯>()³  ()⁴⎯>()⁵  ()⁶<⎯()⁷  ()⁸  ()¹
                            \________⮭__________⮭ 

```
## Annotation Graph
Each node of all the three previous graph is stored with a node in the Annotation Graph. It is used to establish the correspondence between the nodes of the different graphs and to annotate the nodes that have a special meaning like a named entity.

**Example:**
```                        
                         Les chats de Jean-Pierre sont marrons.
                                          ⇓
 ()⁰ ⎯⎯.....⎯(AnalysisGraph:11;NamedEntity:PERSON)⎯>(PoSGraph:5)⎯>(DependencyGraph:5)⎯....⎯()¹
                                      \______________________________________⮭
```

## STEPS

**0. Result running from SF100OverallTest in shell **

Target-Project: 35_corina

Target-Class: corina.manip.Truncate

Target-Method: uncrop()V

**1. Identify the target branch**

The target branch is highlighted
<img width="547" alt="Screenshot 2023-01-18 at 8 06 04 PM" src="https://user-images.githubusercontent.com/60120921/213167588-6644852d-1688-4d86-b726-01bfc8445ea4.png">

Note that var s is of user-defined type Sample.
<img width="548" alt="Screenshot 2023-01-18 at 8 23 19 PM" src="https://user-images.githubusercontent.com/60120921/213170542-c480e5d7-0249-4ed6-88b3-2274e723afbc.png">
<img width="363" alt="Screenshot 2023-01-18 at 8 23 33 PM" src="https://user-images.githubusercontent.com/60120921/213170548-1fde1377-1e54-4924-a24e-49086f9c19ee.png">


**2. Find the root node**

Set a breakpoint in ConstructionPathSynthesizer.java to see the value of the root node 

THIS of type DepVariable
<img width="1440" alt="Screenshot 2023-01-18 at 8 08 00 PM" src="https://user-images.githubusercontent.com/60120921/213167937-804d3c15-2394-4fd8-b792-0742ade7e874.png">


**3. Analyze the graph paths**

All relevant nodes in graph paths - there are three nodes, startData, elementCount, THIS

There is no field variable called elementCount, but since it is of type Java.util.Stack, it probably represents a list, either field var 'count' or 'incre' of Sample s.

<img width="1440" alt="Screenshot 2023-01-18 at 8 26 35 PM" src="https://user-images.githubusercontent.com/60120921/213184151-5f00233d-4185-4348-9bb8-cca6f8fb92ac.png">

_Problem: Is there a way to visualize? I tried to see the visualization by adding this statement which doesn't work._

`GraphVisualizer.visualizeComputationGraph(partialGraph, 1000, "visual35");`


**4. Construct Partial Graph**
Method ConstructPartialComputationGraph in class ConstructionPathSynthesizer is used in method getRandomTestcase in class RandomLengthFactory, Line 164.

Set a breakpoint here.

It ought to set values of graph2CodeMap and partialGraph. 

_Problem: It evokes NullPointerException and these two values are not properly set. They are both null. I cannot further track in debug mode_


Screenshot: RandomLengthFactory Line 220

<img width="1000" alt="Screenshot 2023-01-18 at 9 45 54 PM" src="https://user-images.githubusercontent.com/60120921/213187631-cb259283-d55b-4150-842e-626a6e49f009.png">

**[STUCK HERE]**

**5. Generate code Template [expected]**

Based on these two values, legitimizedChromosome in class RandomLengthFactory generates the testcase.

_Problem: need to look into this to see code regarding node-to-stmt relationship._

**6. Get branch distance and update coverage [expected]**

Screenshot from RandomLengthFactory.

<img width="695" alt="Screenshot 2023-01-18 at 9 47 03 PM" src="https://user-images.githubusercontent.com/60120921/213188284-ba0d18d1-b542-40e0-9374-4a1508c48713.png">



_Problem: if it doesn't cover the branch, where/how does it alter the values to gain a less branch distance?_





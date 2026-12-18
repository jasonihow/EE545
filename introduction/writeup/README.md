# Project 1: Introduction [![tests](../../../badges/submit-proj1/pipeline.svg)](../../../pipelines/submit-proj1/latest)

# 1. ROS Nodes, Topics, Publishers, and Subscriber
A node is a program in ROS. Each node has its own job. A topic is used to send messages between nodes.A publisher sends data to a topic, and a subscriber gets data from that topic. They help different nodes communicate with each other.
For example, in Q1, we made a Fibonacci node. It calculates a Fibonacci number and sends the result to `/introduction/fib_output`. Other nodes can subscribe to this topic and get the number.So, nodes can share data through topics, and they don't need to communicate directly.

# 2. What is the purpose of a launch file?
It is an XML-based configuration file that helps us start ROS nodes more easily. We can use one command to start several nodes instead of starting them one by one.

# 3. Rviz screenshot
!["rviz_screenshot"](rviz.png)

# 4. Runtime comparision image
!["runetime comparison image"](Norm_Comparison.png)

# 5. Location and distance for figure_8
!["Location for figure_8"](locations_figure_8.png)
!["Distance for figure_8"](Distances_figure_8.png)

# 6. Location and distance for figure_8_tight
!["Location for figure_8"](locations_tight.png)
!["Distance for figure_8"](Distances_tight.png)


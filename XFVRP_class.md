The route planning is provided with data, started and controlled by the class XFVRP. It is build like an automat, where datas and parameters can be added in any order until start of route planning. After finishing the planning process the result can also be achieved by this class.

## Input
The major input data for the Vehicle Routing Problem (VRP) are the nodes and the edges.

Nodes are divided in certain classes with respect to their function:
* [[Depot]]
* [[Customer]]
* [[Replenishment]]

The edges between nodes contains in the VRP only distance or time informations, so only a metric is necessary:
* [[Metric]]

Most of the planning parameters are related to vehicle types (i.e. capacity, route length, maximal number of routes).
* [[Vehicle]]

The data input for XFVRP starts with ordering of a new input data object at the XFVRP class:

''' [java]
'''

## Parameter

## Execution

## Result


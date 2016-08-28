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

```java
    DepotData depot = xfvrp.addDepot();
    CustomerData customer = xfvrp.addCustomer();
    ReplenishData replenishment = xfvrp.addReplenishment();
    VehicleData vehicle = xfvrp.addVehicle();
```

Afterwards the input data objects offer a lot of setting methods to bring data into the XFVRP. Data can be overwritten by calling a method twice. A closing or finishing method is not necessary. All data are instantly written. The order of calling setting methods is irrelevant.

```java
    depot.setExternID("NAME OF DEPOT");
    depot.setXlong(10);
    customer.setDemand(500.5f);
    customer.setOpen1(123);
    replenishment.setTimeWindow(123, 556);
    replenishment.setExternID("NAME OF REPLENISHMENT");
    vehicle.setCapacity(new float[]{1000f});
    vehicle.setMaxRouteDuration(145);
```

All setting methods return themselves, so there is a fast and clean writting of code for this.

```java
    // New depot
    xfvrp.addDepot().setExternID("NAME OF DEPOT").setXlong(10);
    // New customer
    xfvrp.addCustomer().setDemand(500.5f).setOpen1(123);
    // New replenishment
    xfvrp.addReplenishment().setTimeWindow(123, 556).setExternID("NAME OF REPLENISHMENT");
    // New vehicle type
    xfvrp.addVehicle().setCapacity(new float[]{1000f}).setMaxRouteDuration(145);
```
## Parameter

## Execution

There is no default [[Optimization heuristic]] setup in XFRP yet (is a TO DO). So a it is necessary to choose heuristics to solve the Vehicle Routing Problem. The enum [[XFVRPOptType]] lists all chooseable heuristics. 

```java
    // Neighborhood search with relocating single customer nodes
    xfvrp.addOptType(XFVRPOptType.RELOCATE);
    // 
    xfvrp.addOptType(XFVRPOptType.OPT3);
```
Each heuristic can be stand A good choise could be like this code snippet:

## Result


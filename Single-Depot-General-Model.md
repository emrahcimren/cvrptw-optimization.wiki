Formulation
-----------

Inputs
------

#### Depot

Depot inputs.

#### Customers

Customers inputs.

#### Transportation Matrix

Data frame of drive minutes.

#### Vehicles

Data frame for vehicles.

Sample Data
----
Package has a sample data set

```
from cvrptw_optimization.data import data
data.depots0
data.customers0
data.transportation_matrix0
data.vehicles0
```

How to use
----------

To be able run PuLp model:

```
from cvrptw_optimization.data import data
from cvrptw_optimization import desrochers_et_all_1988 as d
d.run_desrochers_et_all_1988(data.depot,
                             data.locations,
                             data.transportation_matrix,
                             data.vehicles,
                             solver_time_limit_mins=1,
                             mip_gap = 0,
                             solver='or tools')
```

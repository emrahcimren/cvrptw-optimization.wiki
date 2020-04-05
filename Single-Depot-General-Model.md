Formulation
-----------
Add model formulation here.

Inputs
------

Model reads inputs in the specified format as follows. 

#### Depot

Depot inputs.

| LOCATION_NAME   |   LATITUDE |   LONGITUDE |   TIME_WINDOW_START |   TIME_WINDOW_END |   MAXIMUM_CAPACITY |
|:----------------|-----------:|------------:|--------------------:|------------------:|:------------------:|
| DEPOT           |    34.0549 |    -118.179 |                 360 |              1020 |              50000 |

#### Customers

Customers inputs.

| LOCATION_NAME   |   LATITUDE |   LONGITUDE |   STOP_TIME |   TIME_WINDOW_START |   TIME_WINDOW_END |   DEMAND |
|:----------------|-----------:|------------:|------------:|--------------------:|------------------:|:--------:|
| STORE 1         |    34.1541 |    -118.752 |          19 |                 540 |               900 |       20 |
| STORE 2         |    33.8701 |    -117.96  |          17 |                 540 |               900 |       15 |
| STORE 3         |    33.8865 |    -118.326 |          18 |                 540 |               900 |       15 |
| STORE 4         |    33.6768 |    -117.855 |          20 |                 540 |               900 |       10 |
| STORE 5         |    33.9342 |    -117.933 |          15 |                 540 |               900 |       12 |

#### Transportation Matrix

Data frame of drive minutes.

| FROM_LOCATION_NAME   | TO_LOCATION_NAME   |   FROM_LATITUDE |   FROM_LONGITUDE |   TO_LATITUDE |   TO_LONGITUDE |   DRIVE_MINUTES |   HAVERSINE_DISTANCE_MILES |   TRANSPORTATION_COST |
|:---------------------|:-------------------|----------------:|-----------------:|--------------:|---------------:|----------------:|---------------------------:|:---------------------:|
| DEPOT                | DEPOT              |         34.0549 |         -118.179 |       34.0549 |       -118.179 |          0      |                     0      |                0      |
| DEPOT                | STORE 1            |         34.0549 |         -118.179 |       34.1541 |       -118.752 |         52.2626 |                    39.197  |               52.2626 |
| DEPOT                | STORE 2            |         34.0549 |         -118.179 |       33.8701 |       -117.96  |         27.905  |                    20.9288 |               27.905  |
| DEPOT                | STORE 3            |         34.0549 |         -118.179 |       33.8865 |       -118.326 |         22.4563 |                    16.8422 |               22.4563 |
| DEPOT                | STORE 4            |         34.0549 |         -118.179 |       33.6768 |       -117.855 |         50.0053 |                    37.504  |               50.0053 |

#### Vehicles

Data frame for vehicles.

| VEHICLE_NAME   |   CAPACITY |   VEHICLE_FIXED_COST |
|:---------------|-----------:|:--------------------:|
| VEHICLE 0      |         60 |                    1 |
| VEHICLE 1      |         60 |                    1 |
| VEHICLE 2      |         60 |                    1 |
| VEHICLE 3      |         60 |                    1 |
| VEHICLE 4      |         60 |                    1 |

Sample Data
----
Package has a sample data sets.

```
from cvrptw_optimization.data import data
data.depots0
data.customers0
data.transportation_matrix0
data.vehicles0
```

How to use
----------

To run the PuLp model:

```
from cvrptw_optimization.data import data
from cvrptw_optimization import single_depot_general_model_pulp as sm
solution_objective, solution_paths = sm.run_single_depot_general_model(data.depots0, 
                                                                       data.customers0, 
                                                                       data.transportation_matrix0, 
                                                                       data.vehicles0,
                                                                       bigm=100000000,
                                                                       mip_gap=0.001,
                                                                       solver_time_limit_minutes=10,
                                                                       enable_solution_messaging=1,
                                                                       solver_type='PULP_CBC_CMD')
```

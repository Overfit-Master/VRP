# Vehicle Routing Problem

This project is Assignment 1 of PolyU COMP5511. For detailed information, please refer to the [COMP5511_Assignment_1_2025.pdf](./COMP5511_Assignment_1_2025.pdf) file.

It consists of five questions, which will be introduced sequentially in the following sections. All problems are solved using a **Genetic Algorithm (GA)**, and all GA operators are **manually implemented** without using external libraries such as **DEAP** or others.


## CLASSICAL VRP

In this problem, the vehicle has a limited capacity and must return to the depot for replenishment while delivering to 100 customers. Two schemes are implemented: **single-depot replenishment** and **multi-depot replenishment**.

The corresponding codes (with detailed comments) can be found in [Question1.ipynb](./Question1.ipynb) and [Question1_Multi.ipynb](./Question1_Multi.ipynb), respectively.

Please refer to [Visualization.ipynb](./Visualization.ipynb) for the visualization code, which integrates both **capacity checking for each vehicle delivery** and **total distance calculation**.
(Unless otherwise specified, the visualization of subsequent solutions also follows the implementation in this file.)

### Single Depot Result

> **路线汇总**  
> Route 1 节点数: 23, 载重: 197.0  
> Route 2 节点数: 17, 载重: 196.0  
> Route 3 节点数: 17, 载重: 199.0  
> Route 4 节点数: 19, 载重: 197.0  
> Route 5 节点数: 16, 载重: 195.0  
> Route 6 节点数: 8, 载重: 127.0  
>  
> **总行驶距离:** 1230.28

![Q1 single depot route map](./result/Q1_single_route.png)

### Multiple Depots Result

> **路线汇总**  
> Route 1 节点数: 14, 载重: 186.0  
> Route 2 节点数: 16, 载重: 200.0   
> Route 3 节点数: 17, 载重: 193.0   
> Route 4 节点数: 17, 载重: 198.0   
> Route 5 节点数: 21, 载重: 194.0   
> Route 6 节点数: 15, 载重: 140.0   
>
> **总行驶距离: 907.45**

![Q1 multiple depots route map](./result/Q1_multi_route.png)

## STOCHASTIC DEMAND PROBLEM

In this problem, customer demand follows a **normal distribution** and varies randomly. Therefore, each vehicle must **reserve part of its capacity** to ensure route stability — that is, to prevent delivery failure (needing to return to the depot) when customer demand fluctuates upward within a normal range.

At the same time, the objective is to **minimize the total travel distance** as much as possible.

Therefore, by performing **multiple simulated deliveries** for each route and applying a **penalty function** to constrain the vehicle’s maximum capacity, the stability of successful deliveries across simulations can be ensured.

Combining this with the objective of **minimizing total travel distance**, the overall criterion is used as the **fitness function** for solving this problem.

The corresponding codes (with detailed comments) can be found in [Question2.ipynb](./Question2.ipynb) and [Question1_Multi.ipynb](./Question2_Multi.ipynb), respectively.

### Single Depot Result

> **路线汇总**  
> Route 1 节点数: 20, 载重: 185.0  
> Route 2 节点数: 17, 载重: 186.0  
> Route 3 节点数: 13, 载重: 184.0  
> Route 4 节点数: 15, 载重: 185.0  
> Route 5 节点数: 18, 载重: 185.0  
> Route 6 节点数: 17, 载重: 186.0  
>
> **总行驶距离: 1922.58**

![Q2 single depot route map](./result/Q2_single_route.png)

### Multiple Depot Result

> **路线汇总**  
> Route 1 节点数: 20, 载重: 185.0  
> Route 2 节点数: 16, 载重: 186.0  
> Route 3 节点数: 13, 载重: 184.0  
> Route 4 节点数: 17, 载重: 184.0  
> Route 5 节点数: 16, 载重: 185.0   
> Route 6 节点数: 18, 载重: 187.0    
>  
> **总行驶距离: 1416.45**  

![Q2 multiple depot route map](./result/Q2_multi_route.png)

##  LARGE-SCALE OPTIMIZATION PROBLEM

This problem is generally similar to the first one, **CLASSICAL VRP**, except that the **number of customers has been doubled**.

For large-scale VRP problems, customer clustering is first performed based on their coordinates, and deliveries are then conducted by cluster.

The main difference lies in the **GA implementation** — to prevent delivering to a new cluster before completing the current one, the **population initialization, selection, crossover, and mutation** processes are all modified to operate **within each cluster**.

Please refer to [Question3.ipynb](./Question3.ipynb) and [Question3_Multi.ipynb](./Question3_Multi.ipynb) for the **single-depot** and **multi-depot** implementations, respectively.

Refer to [Question3_CreateData.ipynb](./Question3_CreateData.ipynb) for the code that constructs **200 customers**; read the 200 customers CSV file , then run [Question3_Cluster.ipynb](./Question3_Cluster.ipynb) to perform **clustering** and produce the final **200-customer dataset** with **cluster labels**.

Run [Cluster_Visualization.ipynb](./Cluster_Visualization.ipynb) to visualize the clustering results.

### Clsuter Result Visualization

![Q3 12 clusters result](./result/Q3_cluster_result.png)

### Single Depot Result

> **路线汇总**  
> Route 1 节点数: 19, 载重: 195.0  
> Route 2 节点数: 15, 载重: 186.0  
> Route 3 节点数: 17, 载重: 185.0  
> Route 4 节点数: 15, 载重: 193.0  
> Route 5 节点数: 17, 载重: 197.0  
> Route 6 节点数: 20, 载重: 195.0  
> Route 7 节点数: 16, 载重: 190.0  
> Route 8 节点数: 15, 载重: 193.0  
> Route 9 节点数: 20, 载重: 198.0  
> Route 10 节点数: 18, 载重: 199.0  
> Route 11 节点数: 20, 载重: 200.0  
> Route 12 节点数: 8, 载重: 91.0  
>    
> **总行驶距离: 4180.45**  

![Q3 single depot route map](./result/Q3_single_route.png)

### Multiple Depot Result

> **路线汇总**  
> Route 1 节点数: 18, 载重: 194.0  
> Route 2 节点数: 15, 载重: 195.0  
> Route 3 节点数: 16, 载重: 196.0  
> Route 4 节点数: 20, 载重: 184.0  
> Route 5 节点数: 15, 载重: 197.0  
> Route 6 节点数: 18, 载重: 200.0  
> Route 7 节点数: 19, 载重: 191.0  
> Route 8 节点数: 16, 载重: 198.0  
> Route 9 节点数: 16, 载重: 193.0  
> Route 10 节点数: 18, 载重: 192.0  
> Route 11 节点数: 18, 载重: 193.0  
> Route 12 节点数: 11, 载重: 89.0  
>   
> **总行驶距离: 3064.62**

![Q3 multi depots route map](./result/Q3_multi_route.png)

## MULTI-OBJECTIVE OPTIMIZATION PROBLEM

This problem requires incorporating **customer efficiency** into the optimization: **maximize total delivery efficiency** while **minimizing total travel distance**.

Since the two objectives are opposed, **weight balancing** is needed to obtain the optimal solution.

### Weighted

The **weighted method** applies weights **w** and **1−w** to the **total distance** and **total efficiency**, respectively, and then sums them to form a single objective function for optimization.

Here, **w = 0.5** is chosen to **balance** the two objectives equally.

For detailed implementation and code, please refer to [Question4_Weighted.ipynb](./Question4_Weighted.ipynb)



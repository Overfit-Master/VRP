# Vehicle Routing Problem

This project is Assignment 1 of PolyU COMP5511. For detailed information, please refer to the [COMP5511_Assignment_1_2025.pdf](./COMP5511_Assignment_1_2025.pdf) file.

It consists of five questions, which will be introduced sequentially in the following sections. All problems are solved using a **Genetic Algorithm (GA)**, and all GA operators are **manually implemented** without using external libraries such as **DEAP** or others.

## Environment Setting

Creating conda virtual environment with [environment.yaml](./environment.yaml) by following command:

```shell
conda create -f environment.yaml
```

## CLASSICAL VRP

In this problem, the vehicle has a limited capacity and must return to the depot for replenishment while delivering to 100 customers. Two schemes are implemented: **single-depot replenishment** and **multi-depot replenishment**.

The corresponding codes (with detailed comments) can be found in [Question1.ipynb](./Question1.ipynb) and [Question1_Multi.ipynb](./Question1_Multi.ipynb), respectively.

Please refer to [Visualization.ipynb](./Visualization.ipynb) for the visualization code, which integrates both **capacity checking for each vehicle delivery** and **total distance calculation**.
(Unless otherwise specified, the visualization of subsequent solutions also follows the implementation in this file.)

### Single Depot Result

> **路线汇总**  
> Route 1 (from Depot 0) | 客户数: 23 | 载重: 197.0 / 200  
> Route 2 (from Depot 0) | 客户数: 17 | 载重: 196.0 / 200  
> Route 3 (from Depot 0) | 客户数: 17 | 载重: 199.0 / 200  
> Route 4 (from Depot 0) | 客户数: 19 | 载重: 197.0 / 200  
> Route 5 (from Depot 0) | 客户数: 16 | 载重: 195.0 / 200  
> Route 6 (from Depot 0) | 客户数:  8 | 载重: 127.0 / 200   
>    
> **总行驶距离:** 1230.28

![Q1 single depot route map](./result/Q1_single_route.png)

### Multiple Depots Result

> **路线汇总**  
> Route 1 (from Depot 0) | 客户数: 14 | 载重: 186.0 / 200  
> Route 2 (from Depot 3) | 客户数: 16 | 载重: 200.0 / 200  
> Route 3 (from Depot 4) | 客户数: 17 | 载重: 193.0 / 200  
> Route 4 (from Depot 2) | 客户数: 17 | 载重: 198.0 / 200  
> Route 5 (from Depot 1) | 客户数: 21 | 载重: 194.0 / 200  
> Route 6 (from Depot 1) | 客户数: 15 | 载重: 140.0 / 200   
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
> Route 1 (from Depot 0) | 客户数: 20 | 载重: 185.0 / 200    
> Route 2 (from Depot 0) | 客户数: 17 | 载重: 186.0 / 200     
> Route 3 (from Depot 0) | 客户数: 13 | 载重: 184.0 / 200  
> Route 4 (from Depot 0) | 客户数: 15 | 载重: 185.0 / 200  
> Route 5 (from Depot 0) | 客户数: 18 | 载重: 185.0 / 200  
> Route 6 (from Depot 0) | 客户数: 17 | 载重: 186.0 / 200   
>  
> **总行驶距离: 1922.58**    
> **Simulation times:100000 | Avaliable rate:65.90%**    

![Q2 single depot route map](./result/Q2_single_route.png)

> **路线汇总**  
> Route 1 (from Depot 0) | 客户数: 23 | 载重: 182.0 / 200  
> Route 2 (from Depot 0) | 客户数: 15 | 载重: 181.0 / 200   
> Route 3 (from Depot 0) | 客户数: 16 | 载重: 179.0 / 200  
> Route 4 (from Depot 0) | 客户数: 13 | 载重: 181.0 / 200  
> Route 5 (from Depot 0) | 客户数: 18 | 载重: 182.0 / 200  
> Route 6 (from Depot 0) | 客户数: 12 | 载重: 177.0 / 200     
> Route 7 (from Depot 0) | 客户数: 03 | 载重: 30.0  / 200    
>  
> **总行驶距离: 2226.34**
> **Simulation times:100000 | Avaliable rate:87.12%**  

![Q2 single depot route map](./result/Q2_single_long.png)


### Multiple Depot Result

> **路线汇总**  
> Route 1 (from Depot 0) | 客户数: 20 | 载重: 185.0 / 200  
> Route 2 (from Depot 1) | 客户数: 16 | 载重: 186.0 / 200  
> Route 3 (from Depot 4) | 客户数: 13 | 载重: 184.0 / 200  
> Route 4 (from Depot 1) | 客户数: 17 | 载重: 184.0 / 200  
> Route 5 (from Depot 0) | 客户数: 16 | 载重: 185.0 / 200  
> Route 6 (from Depot 3) | 客户数: 18 | 载重: 187.0 / 200      
>    
> **总行驶距离: 1416.45**      
> **Simulation times:100000 | Avaliable rate:65.44%**

![Q2 multiple depot route map](./result/Q2_multi_route.png)

> **路线汇总**  
> Route 1 (from Depot 0) | 客户数: 17 | 载重: 178.0 / 200  
> Route 2 (from Depot 0) | 客户数: 19 | 载重: 179.0 / 200  
> Route 3 (from Depot 2) | 客户数: 15 | 载重: 181.0 / 200  
> Route 4 (from Depot 2) | 客户数: 19 | 载重: 178.0 / 200  
> Route 5 (from Depot 3) | 客户数: 14 | 载重: 178.0 / 200  
> Route 6 (from Depot 4) | 客户数: 13 | 载重: 179.0 / 200  
> Route 7 (from Depot 1) | 客户数:  3 | 载重: 38.0  / 200  
>    
> **总行驶距离: 1459.47**  
> **Simulation times:100000 | Avaliable rate:90.75%**

![Q2 multiple depot route map](./result/Q2_multi_long.png)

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
> Route 1 (from Depot 0) | 客户数: 19 | 载重: 195.0 / 200  
> Route 2 (from Depot 0) | 客户数: 15 | 载重: 186.0 / 200  
> Route 3 (from Depot 0) | 客户数: 17 | 载重: 185.0 / 200  
> Route 4 (from Depot 0) | 客户数: 15 | 载重: 193.0 / 200  
> Route 5 (from Depot 0) | 客户数: 17 | 载重: 197.0 / 200  
> Route 6 (from Depot 0) | 客户数: 20 | 载重: 195.0 / 200  
> Route 7 (from Depot 0) | 客户数: 16 | 载重: 190.0 / 200  
> Route 8 (from Depot 0) | 客户数: 15 | 载重: 193.0 / 200  
> Route 9 (from Depot 0) | 客户数: 20 | 载重: 198.0 / 200  
> Route 10 (from Depot 0) | 客户数: 18 | 载重: 199.0 / 200  
> Route 11 (from Depot 0) | 客户数: 20 | 载重: 200.0 / 200  
> Route 12 (from Depot 0) | 客户数:  8 | 载重: 91.0  / 200     
>        
> **总行驶距离: 4180.45**  

![Q3 single depot route map](./result/Q3_single_route.png)

### Multiple Depot Result

> **路线汇总**  
> Route 1 (from Depot 0) | 客户数: 18 | 载重: 194.0 / 200  
> Route 2 (from Depot 2) | 客户数: 15 | 载重: 195.0 / 200  
> Route 3 (from Depot 3) | 客户数: 16 | 载重: 196.0 / 200  
> Route 4 (from Depot 4) | 客户数: 20 | 载重: 184.0 / 200  
> Route 5 (from Depot 4) | 客户数: 15 | 载重: 197.0 / 200  
> Route 6 (from Depot 3) | 客户数: 18 | 载重: 200.0 / 200  
> Route 7 (from Depot 3) | 客户数: 19 | 载重: 191.0 / 200  
> Route 8 (from Depot 4) | 客户数: 16 | 载重: 198.0 / 200  
> Route 9 (from Depot 4) | 客户数: 16 | 载重: 193.0 / 200  
> Route 10 (from Depot 4) | 客户数: 18 | 载重: 192.0 / 200  
> Route 11 (from Depot 1) | 客户数: 18 | 载重: 193.0 / 200  
> Route 12 (from Depot 2) | 客户数: 11 | 载重: 89.0  / 200    
>     
> **总行驶距离: 3064.62**

![Q3 multi depots route map](./result/Q3_multi_route.png)

## MULTI-OBJECTIVE OPTIMIZATION PROBLEM

This problem requires incorporating **customer efficiency** into the optimization: **maximize total delivery efficiency** while **minimizing total travel distance**.

Since the two objectives are opposed, **weight balancing** is needed to obtain the optimal solution.

### Weighted

The **weighted method** applies weights **w** and **1−w** to the **total distance** and **total efficiency**, respectively, and then sums them to form a single objective function for optimization.

Here, **w = 1** is chosen to get the highest performace between distance and efficiency

For detailed implementation and code, please refer to [Question4_Weighted.ipynb](./Question4_Weighted.ipynb)

> **路线汇总**  
> Route 1 (from Depot 0) | 客户数: 14 | 载重: 186.0 / 200  
> Route 2 (from Depot 3) | 客户数: 16 | 载重: 200.0 / 200  
> Route 3 (from Depot 4) | 客户数: 17 | 载重: 193.0 / 200  
> Route 4 (from Depot 2) | 客户数: 17 | 载重: 198.0 / 200  
> Route 5 (from Depot 1) | 客户数: 21 | 载重: 194.0 / 200  
> Route 6 (from Depot 1) | 客户数: 15 | 载重: 140.0 / 200  
>  
> **总行驶距离: 907.45**  
> **总配送效率：5747.31**  

![Q4 weighted route map](./result/Q4_weighted_route.png)

### Pareto

In the **Pareto algorithm**, each solution is assigned a **rank** based on the concept of **dominance**; solutions with the same rank are then ordered by **crowding distance**.

Unlike standard GA iterations, Pareto-based evolution does **not** generate the next population purely by fitness. Instead, it selects the required number of top solutions for the next iteration **according to rank and crowding distance**.

In the end, the **rank-1** set will include (at least) the two extreme solutions: the one with the **lowest total travel distance** and the one with the **highest total delivery efficiency**. The **final best solution** is chosen **between these two** based on **crowding distance**.

For detailed implementation and code, please refer to [Question4_Pareto.ipynb](./Question4_Pareto.ipynb)

> **路线汇总**  
> Route 1 (from Depot 0) | 客户数: 16 | 载重: 193.0 / 200  
> Route 2 (from Depot 3) | 客户数: 15 | 载重: 188.0 / 200  
> Route 3 (from Depot 2) | 客户数: 17 | 载重: 192.0 / 200  
> Route 4 (from Depot 4) | 客户数: 17 | 载重: 191.0 / 200  
> Route 5 (from Depot 1) | 客户数: 17 | 载重: 186.0 / 200  
> Route 6 (from Depot 2) | 客户数: 18 | 载重: 161.0 / 200  
>  
> **总行驶距离: 924.54**  
> **总配送效率：6188.71**

![Q4 pareto route map](./result/Q4_pareto_route.png)

## PICKUP AND DELIVERY PROBLEM

In this problem, the demand of some randomly selected customers changes from **delivery** to **pickup**, causing the vehicle’s load to **increase during the route**.

Therefore, before each departure from the depot, the vehicle **pre-scans the upcoming customer demands** and **dynamically sets its initial load** accordingly.

For detailed implementation and code, please refer to [Question5_CreateData.ipynb](./Question5_CreateData.ipynb) and [Question5_Multi.ipynb](./Question5_Multi.ipynb).

> **路线汇总**  
> Route 1 (from Depot 0) | 客户数: 12 | 载重: 54.0  / 200  
> Route 2 (from Depot 2) | 客户数: 52 | 载重: 188.0 / 200  
> Route 3 (from Depot 4) | 客户数: 36 | 载重: 177.0 / 200  
>  
> **总行驶距离: 865.15**  

![Q5 multi depot route map](./result//Q5_route.png)

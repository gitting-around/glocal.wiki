# Welcome to the GLOCAL wiki!

In this page we report on the results of the simulations performed for all combinations of the following parameters:

#fails in {0,1,2,3,4,5,6,7}

#tasks in {50,100,150}

#communication range in {20,50,100,150}

Results are over these metrics: mission duration, #messages, #requests to planner, #completed tasks, #missions completed, #fails.

## Communication range = 20m

### 3D plots

[X,Y] = meshgrid(1:0.5:10,1:20);

Z = sin(X) + cos(Y);

surf(X,Y,Z);


fig2plotly(gcf, 'TreatAs', 'surf');

### 2D plots

## Communication range = 50m

### 3D plots

### 2D plots

## Communication range = 100m

### 3D plots

### 2D plots

## Communication range = Infinite

### 3D plots

### 2D plots

------UNDER CONSTRUCTION------


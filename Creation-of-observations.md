To establish the initial observations, two coefficients a and b are chosen at random, with a possible range of (-5.5).
Once created, we calculate the line y = ax+ b, to which we add random noise (y+s), where the noise is determined by a normal distribution.´
To visualize the straight line and the initial observations, this code is executed: 
```
plt.plot(x,y,marker='o', label='initial straight line (y)')
plt.scatter(x,yi,color='red',label='observed values (yi)')
plt.xlabel('x') 
plt.ylabel('y') 
plt.title(" Representation of the observed values and the initial line ")
plt.legend()
plt.show()
```
Both coefficients are saved until the end of the practice to compare then the different solutions with the original data. In fact, the error or cost function will be given by Mean Squared Error: 


![image](https://github.com/annam27/SciCommProjAssig-u199965/assets/92887280/ce82c58a-2c7f-4003-bb43-9e353d059304)
 

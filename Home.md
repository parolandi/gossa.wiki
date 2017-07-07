Welcome to the gossa wiki!

# Design
One upon a time, there were models and modellers, solvers and kernels:

* **models** are the math, you write them as you wish
* **modellers** wrap models according to a standard interface
  * to begin these will be explicit NLAs, but the abstractions will grow
* **solvers** can solve a system of equations, they implement a numerical method
  * to begin with, these will just "evaluate", as that's all there is for an explicit NLA
* _kernels_ combine modellers and solvers

In the future there shall be **problems**, **studies**, **engines**... and much more.
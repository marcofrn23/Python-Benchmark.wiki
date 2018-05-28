
## Algorithms
- ***Runge-Kutta's 4th order method for solving differential equations (ODEs).***
The RK numerical methods offer a way to approximately determine the trend of a function by evaluating it in precise points. It derives from Taylor's formula, and the higher the order the higher the accuracy. The 4th order method has an accuracy of *O(h^5)*. It requires more computation than classic Euler's method, but it is much more precise, and this is the reason why it is used in real applications.

- ***LU Factorization.***
The LU factorization is a matrix operation performed before the back resolution of a system with that matrix as associated matrix (Ax = b).
It produces A Lower-triangular matrix (L), an Upper-triangular other (U) and a matrix P of pivoting so that PA = LU. U coincides with the matrix resulting from Gaussian elimination on A. After factoring, the system can be solved first solving the system Ux = y, and then Ly = b. Using this algorithm, a system can be solved with *O(n^2)* operations rather than *O(n^3)*.
```
import numpy as np

# Covariance blocks
Sigma_11 = np.array([
    [100, 40],
    [40, 64]
])

Sigma_12 = np.array([
    [5, 10, -2],
    [3, 8, -1]
])

Sigma_21 = Sigma_12.T

Sigma_22 = np.array([
    [25, -5, 2],
    [-5, 4, -1],
    [2, -1, 1]
])

# Conditional covariance
Sigma_1_given_2 = (
    Sigma_11
    - Sigma_12 @ np.linalg.inv(Sigma_22) @ Sigma_21
)

print(Sigma_1_given_2)
# Means
mu_1 = np.array([
    170,   # mean height
    70     # mean weight
])

mu_2 = np.array([
    20,    # mean age
    5,     # mean study hours
    7      # mean sleep hours
])

# Observed values of y_2
y_2 = np.array([
    22,    # observed age
    7,     # observed study hours
    6      # observed sleep hours
])

# Conditional mean
mu_1_given_2 = (
    mu_1
    + Sigma_12 @ np.linalg.inv(Sigma_22) @ (y_2 - mu_2)
)

print("Conditional mean:")
print(mu_1_given_2)

```
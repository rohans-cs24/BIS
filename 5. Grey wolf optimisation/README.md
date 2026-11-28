# Grey Wolf Optimiser
## Problem statement
https://upcommons.upc.edu/server/api/core/bitstreams/e62f4510-ca6d-4f56-abab-bd5817c50f65/content  
the optimization of a hybrid microgrid designed to supply energy to a mining plant with a demand of 1.5 MW, connected to a weak power grid. The microgrid integrates several energy sources: solar, wind, microturbine, diesel generator, and battery storage. Energy management is optimized for a 24-hour horizon using the MultiObjective Gray Wolf Optimizer (MO-GWO). This algorithm
allows finding optimal solutions by balancing the minimization
of three objectives: energy generation costs, CO2 emissions, and
flattening of the demand curve from the grid perspective. The
development and analysis of the results were carried out in
Python, using the Spyder integrated development environment.

```py
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# 24-hour Time Horizon
hours = np.arange(24)

# Load Demand Profile (Mining plant with peak around 1.5 MW)
# Base load of 1.0 MW with peaks up to 1.5 MW
np.random.seed(42)
demand = 1.0 + 0.5 * np.sin(2 * np.pi * hours / 24 - np.pi/2) + np.random.normal(0, 0.05, 24)
demand = np.clip(demand, 0.8, 1.5)  # Ensure demand stays within realistic bounds (MW)

# Renewable Generation Profiles (Normalized to capacity)
solar_profile = np.clip(np.sin(2 * np.pi * hours / 24 - np.pi/2) + 0.2, 0, 1)
solar_profile[hours < 6] = 0
solar_profile[hours > 18] = 0

wind_profile = np.clip(0.5 + 0.3 * np.cos(2 * np.pi * hours / 12) + np.random.normal(0, 0.1, 24), 0.1, 1.0)

# Create a DataFrame to view the profiles
profiles_df = pd.DataFrame({
    'Hour': hours,
    'Demand (MW)': demand,
    'Solar Profile': solar_profile,
    'Wind Profile': wind_profile
})

display(profiles_df.head(24))
```

<img width="616" height="460" alt="image" src="https://github.com/user-attachments/assets/6cb1e75c-24e0-4401-8b15-ba20e44c5052" />


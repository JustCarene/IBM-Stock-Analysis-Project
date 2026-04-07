import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd

# Creating dummy data to visualize the correct layout
data = {
    'Recession': [0, 0, 0, 0, 0, 1, 1, 1, 1, 1],
    'Vehicle_Type': ['Sedan', 'SUV', 'Sports', 'Hatchback', 'Pickup'] * 2,
    'Automobile_Sales': [2500, 2800, 1500, 1200, 2000, 1200, 1400, 600, 700, 900]
}
df_sample = pd.DataFrame(data)

# --- THE CHART CODE FOR THE RUBRIC ---
plt.figure(figsize=(10, 6))

# X-axis MUST be Recession (the two periods)
# Hue MUST be Vehicle_Type (the five bars)
sns.barplot(data=df_sample, x='Recession', y='Automobile_Sales', hue='Vehicle_Type')

plt.title('Average Automobile Sales by Vehicle Type: Recession vs. Non-Recession')
plt.xticks(ticks=[0, 1], labels=['Non-Recession', 'Recession']) # Labels the two periods
plt.xlabel('Economic Period')
plt.ylabel('Average Sales')
plt.legend(title='Vehicle Type')

plt.savefig('Bar_Chart.png')
plt.show()

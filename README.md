# EXNO-6-DS-DATA VISUALIZATION USING SEABORN LIBRARY

# Aim:
  To Perform Data Visualization using seaborn python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
```
import pandas as pd

data = {
    'Order_ID': range(1, 21),

    'Month': [
        'Jan', 'Jan', 'Feb', 'Feb', 'Mar', 'Mar',
        'Apr', 'Apr', 'May', 'May', 'Jun', 'Jun',
        'Jul', 'Jul', 'Aug', 'Aug', 'Sep', 'Oct',
        'Nov', 'Dec'
    ],

    'Product': [
        'Laptop', 'Mobile', 'Laptop', 'Tablet', 'Mobile', 'Laptop',
        'Tablet', 'Accessories', 'Laptop', 'Mobile', 'Tablet', 'Laptop',
        'Mobile', 'Accessories', 'Laptop', 'Tablet', 'Mobile', 'Laptop',
        'Mobile', 'Laptop'
    ],

    'Category': [
        'Electronics', 'Electronics', 'Electronics', 'Electronics',
        'Electronics', 'Electronics', 'Electronics', 'Accessories',
        'Electronics', 'Electronics', 'Electronics', 'Electronics',
        'Electronics', 'Accessories', 'Electronics', 'Electronics',
        'Electronics', 'Electronics', 'Electronics', 'Electronics'
    ],

    'Region': [
        'North', 'South', 'East', 'West', 'North', 'South',
        'East', 'West', 'North', 'South', 'East', 'West',
        'North', 'South', 'East', 'West', 'North', 'South',
        'East', 'West'
    ],

    'Quantity': [
        5, 12, 7, 6, 15, 8, 10, 20, 9, 14,
        7, 11, 18, 25, 10, 8, 16, 12, 20, 15
    ],

    'Unit_Price': [
        60000, 25000, 62000, 30000, 27000, 65000,
        32000, 5000, 68000, 28000, 31000, 70000,
        30000, 4500, 72000, 33000, 29000, 75000,
        31000, 78000
    ],

    'Sales': [
        300000, 300000, 434000, 180000, 405000, 520000,
        320000, 100000, 612000, 392000, 217000, 770000,
        540000, 112500, 720000, 264000, 464000, 900000,
        620000, 1170000
    ],

    'Profit': [
        60000, 45000, 85000, 27000, 65000, 90000,
        48000, 20000, 110000, 60000, 35000, 130000,
        85000, 25000, 120000, 40000, 70000, 150000,
        95000, 190000
    ],

    'Advertising': [
        20000, 18000, 25000, 12000, 22000, 28000,
        16000, 8000, 30000, 20000, 14000, 35000,
        26000, 10000, 32000, 15000, 24000, 40000,
        30000, 45000
    ]
}

df = pd.DataFrame(data)

df
```
<img width="1141" height="696" alt="image" src="https://github.com/user-attachments/assets/d269362a-e361-4218-a7ba-94185d7e92ec" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a0d9c390-7c6d-4240-acc7-b5388d6e4755" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a4aab227-52d2-4074-8955-166d49ae19fd" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ba86d1cb-7833-4cf7-b070-66fcc0a85a86" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/89d5cd0c-f75a-45a1-82da-4f41126252f9" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bdee3a9c-6e30-4775-93e9-4f800b3fbd02" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/aaa8e830-6e8e-4f8d-bc52-aff639da1ca5" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ab3bfa2f-003e-4a8b-a0d8-aa8d86eddbb3" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a3b80eda-2527-4926-921f-8abdd615161d" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/66279ff5-5527-4516-9803-ad8358fda88d" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5e9209b2-1089-4eba-b9c3-18e58d7e5db8" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ba74a5b4-8bfd-477f-9f22-faeffd7f6554" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c773560a-1a87-4120-b585-3de75c3973f7" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6641d7ed-8a7b-4b9e-8204-08be9bbc8e47" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/488c91e6-aa0f-4752-9f14-83dfe48a3376" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b2568884-52f4-4319-b85a-20fdc2ba4d22" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/17e5e6e4-aae8-465c-a9c7-92e22eb8dbe1" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f5dedbf9-548d-48f9-b002-f88f9224c731" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6a1deb49-f57b-43b0-9b6e-bc330f9b8b44" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d456ad2d-3d43-4b74-80e0-d774d21462dd" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/adbc9a85-cc14-42a7-8335-b47984a6005f" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e587f6a3-bf79-461b-a79b-b160d3e3de38" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bec34ee2-02a5-4921-a4b3-c630dc58832b" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6ccd24a9-3f51-426f-8bb1-da6b712ba8d6" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b07200f3-8dcb-43fe-adab-5777ce827f93" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ff14c6d2-65b5-469e-b93a-369713483fcf" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a04142dd-d813-4a8d-9326-e61550fd1a85" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/42b2bd32-d175-4fc0-8237-ad76c84cb367" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/aa45c3a7-d944-4861-ba5d-6f6d747bcaa8" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/33303909-9969-497b-b6b4-7f2a8e316ce6" />

# Result:
Thus the program to perform Data Visualization using seaborn python library for the given data is implemented.

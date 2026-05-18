# Pandas Basics: Pokemon Data Analysis

Welcome to my very first AI/ML repository! In this project, I am learning how to use the **Pandas** library in Python to explore, clean, and manipulate real-world data.

---

## Project Structure

This repository is kept simple and contains exactly three files:
*   **`README.md`**: This page (the documentation for the project).
*   **`Learning_pandas.ipynb`**: The notebook demonstrating basic Pandas functions.
*   **`sample_pokemon.csv`**: A small 20-row sample of the dataset used to test the code.

---

##  About the Dataset

The full dataset used for this project is the **Pokemon Dataset**. 
*   **Full Data Source:** You can find and download the complete dataset on the [Kaggle Dataset Link](https://www.kaggle.com/datasets/rounakbanik/pokemon).
*   **What it tracks:** It contains the characteristics and combat statistics of various Pokémon across different generations, including:
    *   **Name:** The identity of each Pokémon.
    *   **Type 1 & Type 2:** The elemental properties of the Pokémon (e.g., Grass, Poison, Fire, Flying) which dictate its strengths and weaknesses.
    *   **HP (Hit Points):** The health value defining how much damage a Pokémon can take before fainting.
    *   **Attack & Defense:** The base metrics used for calculating physical damage dealt and received.
    *   **Sp. Atk & Sp. Def:** The base metrics used for calculating special (elemental/magical) damage dealt and received.
    *   **Speed:** Determines which Pokémon moves first during a combat turn.
    *   **Generation:** The specific video game era/region the Pokémon was introduced in (numbered 1 through 6 or higher).
    *   **Legendary:** A True/False flag indicating if the Pokémon belongs to the rare, high-tier "Legendary" category.

---

##  Key Pandas Concepts Implemented

In my code file, I have successfully implemented and practiced the following fundamental Pandas operations:

1.  **Data Loading:** Reading the `.csv` file using `pd.read_csv()`.
2.  **Data Inspection:** Using `.head()`, `.info()`, and `.describe()` to understand data shapes, column types, and basic statistics.
3.  **Data Filtering:** Slicing the dataframe to isolate specific conditions (e.g., finding pokemon names with an **HP > 50** or an **Attack > 60**).
4.  **Column Selection:** Using basic indexing to view specific features like `Speed`.

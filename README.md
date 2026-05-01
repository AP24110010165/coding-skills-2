# Smart Budget Optimization System

A modular Python project that demonstrates the use of **Dynamic Programming** and **Greedy Algorithms** to solve budget allocation problems (Knapsack Problems).

## 📌 Project Description
The Smart Budget Optimization System is a decision-making tool designed to help users maximize the value of their investments given a fixed budget. It implements two classic computer science algorithms to solve the Knapsack problem:
1. **0/1 Knapsack (Indivisible Items):** Uses Dynamic Programming to find the best combination of whole items.
2. **Fractional Knapsack (Divisible Items):** Uses a Greedy approach to maximize value when items can be purchased in fractions.

This project is ideal for students learning about algorithm complexity, optimization, and real-world applications of data structures.

## 🚀 Algorithms Used
- **Dynamic Programming (0/1 Knapsack):** 
  - Time Complexity: $O(N \times W)$ where $N$ is number of items and $W$ is capacity.
  - Space Complexity: $O(N \times W)$ for the DP table.
- **Greedy Approach (Fractional Knapsack):**
  - Time Complexity: $O(N \log N)$ due to sorting items by value/weight ratio.
  - Space Complexity: $O(N)$ for storing item details.

## 🛠️ How to Run
1. Ensure you have Python 3.x installed.
2. Navigate to the project directory:
   ```bash
   cd Smart-Budget-Optimization-System
   ```
3. Run the application:
   ```bash
   python3 main.py
   ```

## 📊 Example Input/Output
### Input:
- Number of items: 3
- Item 1: Value=60, Weight=10
- Item 2: Value=100, Weight=20
- Item 3: Value=120, Weight=30
- Total Budget: 50

### Output:
- **0/1 Knapsack:** Value 220 (Items 2 and 3)
- **Fractional Knapsack:** Value 240 (Items 1, 2, and 2/3 of Item 3)

## 💡 Applications
- **Financial Portfolios:** Selecting stocks within a budget.
- **Logistics:** Loading trucks with weight limits.
- **Resource Allocation:** Distributing limited supplies during emergencies.
- **Manufacturing:** Cutting raw materials to minimize waste.

## 📁 Project Structure
- `main.py`: The entry point with menu-driven logic.
- `algorithms/`:
  - `knapsack_dp.py`: DP implementation for 0/1 Knapsack.
  - `fractional_knapsack.py`: Greedy implementation for Fractional Knapsack.
- `requirements.txt`: Project dependencies (Standard Library only).
- `README.md`: Project documentation.

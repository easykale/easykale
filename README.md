# Ezekiel Ng Shi Jie 
**Quantitative Systems & Software Engineering | BSc Information Systems, SMU**

I engineer high-performance systems and data-driven infrastructure. My focus lies at the intersection of quantitative analysis, low-latency execution, and systems architecture. 

### ⚔️ Core Competencies
*   **Languages:** Python, Swift, JavaScript, SQL
*   **Data & ML:** Scikit-learn, Pandas, NumPy, Matplotlib
*   **Infrastructure & Concurrency:** asyncio, Docker, AWS, Linux

### 📌 Engineered Systems

**[Regime-Aware Algorithmic Trader]([link-to-repo](https://github.com/easykale/Regime-Aware-Algorithmic-Trader))** | *Python, AWS, Scikit-learn, WebSockets*
An automated execution framework deployed on AWS, designed to eliminate polling latency by streaming 1-minute market data via Binance WebSockets. 
*   **Market Microstructure Classification:** Engineered a signal generation pipeline using a Rolling Hurst Exponent on downsampled 5-minute data to veto execution during random walk phases and minimize drawdown.
*   **Probabilistic Modeling:** Developed a rolling Machine Learning classification layer utilizing an L2-regularized Logistic Regression model.
*   **Dynamic Calibration:** Applied Isotonic Regression to output dynamically calibrated, real-world win probabilities across a 66-asset universe.

**[Local Pantry - Offline-First Inventory System]([link-to-repo](https://github.com/easykale/LocalPantry))** | *Swift, Docker, SwiftUI*
A standalone iOS application architected with a custom, lightweight persistence layer for zero-latency offline data access.
*   **Data Integrity:** Implemented an immutable, append-only transaction log to audit inventory lifecycle events, ensuring strict data integrity between the mutable current state and historical records.
*   **Reproducibility:** Containerized build dependencies with Docker to ensure 100% reproducibility across environments.

### 📈 Current Objectives
*   Deepening expertise in **C++** and memory management for low-latency systems.
*   Studying Stochastic Calculus and advanced Probability paradigms.
*   Actively preparing for the 2027 Quantitative Developer and Software Engineering internship cycle in Singapore. 

📫 **Connect:** www.linkedin.com/in/ezekiel-ng-shi-jie | 📧 ezekiel.ng.2025@computing.smu.edu.sg

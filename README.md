# VLSI Testing - ATPG

A web-based tool and Python implementation for VLSI Testing and Automatic Test Pattern Generation (ATPG).[cite: 2] This repository provides the backend logic to parse digital circuit netlists and generate test patterns using the PODEM algorithm.[cite: 2]

## Features

* **ATPG Implementation**: Core functionality focuses on VLSI testing and ATPG.[cite: 2]
* **PODEM Algorithm**: Utilizes `podem.py` to implement the Path-Oriented Decision Making (PODEM) algorithm for test pattern generation.[cite: 2]
* **Graph Modeling**: Uses `netlist_graph.py` to model digital circuits as graphs for structural analysis and logic simulation.[cite: 2]
* **Pre-loaded Circuit Netlists**: Comes with several standard circuit netlists located in the `netlists/` directory, including:[cite: 2]
  * `4-bit magnitude comparator.txt`[cite: 2]
  * `6 bit ALU.txt`[cite: 2]
  * `8 bit barrel shifter.txt`[cite: 2]
  * `8 bit carry select adder.txt`[cite: 2]
  * `c17.txt`[cite: 2]
* **Flask Application**: The project is wrapped in a Flask web application (`app.py`), requiring `Flask==3.0.3`.[cite: 2]
* **Vercel Ready**: Includes a `vercel.json` configuration file for easy serverless deployment on Vercel.[cite: 2]

## Repository Structure

* `app.py`: The main Flask application entry point.[cite: 2]
* `d.py`: Helper script/module for testing or logic operations.[cite: 2]
* `netlist_graph.py`: Contains the logic to parse and build graph representations of the circuit netlists.[cite: 2]
* `podem.py`: Contains the core logic for the PODEM ATPG algorithm.[cite: 2]
* `requirements.txt`: Lists project dependencies.[cite: 2]
* `vercel.json`: Deployment configuration settings.[cite: 2]
* `netlists/`: Directory holding the text-based netlist files for the circuits being tested.[cite: 2]

## Installation & Setup

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd VLSI-Testing
   ```

2. Set up a virtual environment (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run the Flask application:
   ```bash
   python app.py
   ```

# Smart Campus Energy & Audit System

**CBA-II | Python Programming | MCA Semester I**

## 1. Project Overview

The Smart Campus Energy & Audit System is a Python-based project designed to analyse electricity consumption readings collected from different campus blocks.

The system processes sensor data, removes invalid readings, identifies energy consumption spikes, calculates total energy consumption and estimated electricity costs, and generates an audit report.

## 2. Objectives

- Identify and remove invalid sensor readings.
- Calculate total valid energy consumption.
- Detect abnormal energy consumption spikes.
- Calculate estimated electricity costs.
- Generate a structured energy audit report.
- Implement memory-efficient data processing.

## 3. Technologies Used

- Python
- Object-Oriented Programming (OOP)
- Decorators
- Generators
- Statistics Module
- Datetime Module

## 4. Python Concepts Implemented

1. **Decorators:** Used for audit logging.
2. **Inheritance:** Used to extend the EnergySensor class.
3. **Instance Attributes:** Used to maintain separate readings for each campus block.
4. **Generators:** Used for memory-efficient spike detection with `yield`.
5. **Data Validation:** Used to filter invalid hours and negative energy readings.
6. **Statistics:** Used to calculate mean energy consumption.
7. **Exception-free Empty Data Handling:** Handles empty readings safely.

## 5. Features

- Sensor data ingestion.
- Invalid reading filtering.
- Energy spike detection.
- Total energy consumption calculation.
- Electricity cost estimation.
- Peak consumption identification.
- Mean consumption calculation.
- Automated audit logging.

## 6. Sample Output

The Computer Science Block generates the following results:

| Metric | Value |
|---|---:|
| Total Energy | 219.5 kWh |
| Total Cost | ₹1975.50 |
| Spike Count | 2 |
| Peak Consumption | 72.0 kWh |
| Mean Consumption | 54.875 kWh |

## 7. How to Execute the Program

1. Install Python on your computer.
2. Download or clone this repository.
3. Open the project folder in VS Code or any Python IDE.
4. Run the following command:

```bash
python campus_energy_audit.py
```

## 8. Execution Screenshot

Refer to the `execution_output.png` file uploaded in this repository for the program execution result.

## 9. Conclusion

The Smart Campus Energy & Audit System successfully demonstrates Python programming concepts such as decorators, generators, inheritance, data validation, and statistical analysis.

It provides an efficient way to process campus energy readings and generate useful audit reports.

---

**Assignment:** Competency Based Activity-II (CBA-II)  
**Subject:** Python Programming  
**Academic Year:** 2026-2027

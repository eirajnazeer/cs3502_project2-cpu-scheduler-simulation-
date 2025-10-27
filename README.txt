CPU Scheduling Simulator – README
=================================

Project Overview
----------------
This simulator implements and compares six CPU scheduling algorithms:
FCFS, SJF, Priority, Round Robin, SRTF, and MLFQ.
It allows you to test workloads, view detailed metrics, and export results.

How to Run
----------
1. Open the project in Visual Studio.
2. Press F5 or click "Start Debugging" to launch the app.
3. Use the left menu:
   - **Welcome**: About the project
   - **Scheduler**: Input or load process data
   - **Results**: View tables and metrics
   - **Comparison**: Compare all algorithms

Controls and Buttons
--------------------
• **Number of Processes:** Choose how many processes to simulate.  
• **Set Process Count:** Apply the number.  
• **Load Example:** Load example datasets (CPU-bound, I/O-bound, Mixed).  
• **Generate Random:** Creates random process data.  
• **Clear All:** Clears the table.  
• **Save as CSV:** Exports your data for later testing.  

Algorithms
----------
1. **FCFS** – Non-preemptive, executes in order of arrival.  
2. **SJF** – Shortest Job First (non-preemptive).  
3. **Priority** – Lower number = higher priority.  
4. **Round Robin** – Preemptive with time quantum input (default = 4).  
5. **SRTF** – Shortest Remaining Time First (preemptive).  
6. **MLFQ** – Multi-Level Feedback Queue. Default 3 levels ([2,4,8] quanta).

Quantum & Priority Settings
---------------------------
• **Round Robin:** When prompted, enter Quantum = 4.  
• **MLFQ:** Enter Number of Levels = 3.  
  Each queue will have quantums 2, 4, and 8 respectively.  

Data Sets Used
--------------
• **ProcessData1.csv:** CPU-bound  
• **ProcessData2.csv:** I/O-bound  
• **ProcessData3.csv:** Mixed  

Metrics Measured
----------------
• Waiting Time  
• Turnaround Time  
• Response Time  
• CPU Utilization  
• Throughput  

Output
------
- **Results Table:** For each process → Start, Finish, Waiting, Turnaround  
- **Summary:** Displays average metrics and utilization.  
- **Comparison Table:** Shows all algorithms across workloads.  

Author
------
Name: Eiraj Nazeer  
Course: CS 3502 – Operating Systems  
Instructor: Chris Regan
Semester: Fall 2025  

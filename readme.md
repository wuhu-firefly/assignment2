# COMPX234 Lab 2: Readers-Writers Problem using Monitor
## Student Name: [Your Name]
## Student ID: [Your ID]

---

## 1. Project Overview
This is a monitor-based solution to the classic Readers-Writers synchronization problem in Python.
- Multiple readers can read concurrently when no writer is active.
- Writers have exclusive access to the shared resource.
- Implemented using `threading.Condition` to simulate monitor behavior.

---

## 2. Submitted Files
- `readers_writers.py`: Complete Python implementation
- `README.md`: Project documentation
- `output.txt` (optional): Sample execution output

---

## 3. How to Run
```bash
python readers_writers.py

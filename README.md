# Hospital-Management-System-CPP

A high-performance Command-Line Interface (CLI) application engineered in C++ to optimize hospital workflows, patient queuing, and medical record handling. This project focuses on efficient data structures, custom memory management, and systematic triage sorting algorithms.

---

##  Key Features

* **Automated Workflow:** Streamlines dynamic patient registration, record lookups, and discharge operations.
* **Custom Triage Queuing:** Implements a strict first-come, first-served triage queuing pipeline for clinical efficiency.
* **Optimized Search:** Built-in fast search queries utilizing pointer manipulation to locate patient data records instantly.
* **Memory Management:** Developed with explicit dynamic memory allocation and clean deletion to prevent leaks.

---

##  Data Structures & Architecture

| Component / Feature | Core Data Structure | Tactical Objective / Benefit |
| :--- | :--- | :--- |
| **Patient Database** | Custom Linked List | Allows dynamic insertion and deletion of patient records without memory resizing. |
| **Emergency/Triage Room**| FIFO Queue | Ensures systematic and fair patient processing based on arrival timestamps. |
| **Data Record Pointers** | Raw Pointers (`*`) | Minimizes overhead and optimizes execution speed during node traversal. |

---

##  Compilation & Execution

### 1. Clone the Repository
```bash
git clone [https://github.com/Mohamed-Omar-Sayed/Hospital-Management-System-CPP.git](https://github.com/Mohamed-Omar-Sayed/Hospital-Management-System-CPP.git)
cd Hospital-Management-System-CPP

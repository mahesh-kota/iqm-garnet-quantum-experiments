# IQM Garnet Quantum Experiments 🚀

Hands-on quantum entanglement experiments executed on **real superconducting quantum hardware** (**IQM Garnet — 20 qubits**) via **IQM Resonance** and **Qiskit (`iqm-client[qiskit]`)** in Google Colab.

This repository bridges quantum computing theory (from SWAYAM-NPTEL coursework) with real Noisy Intermediate-Scale Quantum (NISQ) hardware execution.

---

## 📊 Experiment Results (100 Shots Each)

### 1. 2-Qubit Bell State (Ideal Simulator vs. Real QPU)
Comparing Qiskit's ideal `AerSimulator` against real **IQM Garnet** hardware:

| State | Ideal Simulator | IQM Garnet (Real QPU) |
| :--- | :---: | :---: |
| **`00`** | 53 | 49 |
| **`11`** | 47 | 48 |
| **`01`** *(noise)* | 0 | 2 |
| **`10`** *(noise)* | 0 | 1 |
| **Entanglement Fidelity** | **100%** | **97%** |

*Real hardware noise from decoherence and two-qubit gate/readout error accounted for only **3%** of shots.*

---

### 2. 3-Qubit GHZ State (IQM Garnet)
Scaling entanglement up to 3 qubits on **IQM Garnet**:

| State | Counts (100 Shots) |
| :--- | :---: |
| **`000`** | 53 |
| **`111`** | 43 |
| **`110`** *(noise)* | 2 |
| **`100`** *(noise)* | 1 |
| **`101`** *(noise)* | 1 |
| **Entanglement Fidelity** | **96%** |

*Adding a third qubit introduced just **~1%** additional error compared to the 2-qubit Bell state.*

---

### 3. 2-Qubit Grover's Search Algorithm (IQM Garnet)
Searching for the marked state **`|11⟩`** in a single oracle + diffusion iteration on **IQM Garnet** (100 shots):

| State | Ideal Simulator | IQM Garnet (Real QPU) |
| :--- | :---: | :---: |
| **`11`** *(target)* | 100 | 95 |
| **`01`** *(noise)* | 0 | 4 |
| **`10`** *(noise)* | 0 | 1 |
| **`00`** *(noise)* | 0 | 0 |
| **Success Rate** | **100%** | **95%** |

*Even with a deeper circuit, real hardware found the target state **`|11⟩`** **95% of the time** with zero drift into `00`.*

---

## 🛠️ Tech Stack & Setup
- **Hardware:** IQM Garnet (20-qubit superconducting QPU via IQM Resonance)
- **Framework:** Python 3, Qiskit (`qiskit`, `qiskit-aer`), `iqm-client[qiskit]`
- **Environment:** Google Colab (API token stored securely via Colab **Secrets**)

### Quick Run in Colab
1. Open [`IQM_Garnet_Bell_State.ipynb`](IQM_Garnet_Bell_State.ipynb).
2. Add your IQM Resonance API token in Colab **Secrets** under the name `qiskit-colab` and toggle **Notebook access** ON.
3. Run the cells to connect to `IQMProvider("https://resonance.iqm.tech", quantum_computer="garnet", token=token)` and execute the circuits.

---

## 🔜 Next Up
- Comparing the 3-qubit GHZ state against `AerSimulator`
- Running **2-qubit Grover's Search Algorithm** on IQM Garnet

---

## 👤 Author
**Mahesh Rao Kota**  
*B.Tech in Computer Science & Engineering (Data Science), Amrita Sai Institute of Science and Technology*  
- [LinkedIn Post Showcase](https://www.linkedin.com/feed/update/urn:li:activity:7543555763961491456/)

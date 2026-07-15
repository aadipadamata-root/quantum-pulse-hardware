# quantum-pulse-hardware
Quantum Pulse Hardware


# Repository Overview

As the quantum computing ecosystem matures, hardware abstractions are shifting. This repository serves as a technical portfolio tracking the practical transition from traditional pulse scheduling (`qiskit.pulse`) to modern, high-fidelity **Fractional Gate** architectures and full-system physical solvers via **Qiskit Dynamics**. 

This project is built for studying hardware realities, noise vulnerabilities (such as RF and microwave interference), and low-level control systems.

---

# Curriculum Architecture


quantum-pulse-hardware/
│
├── 01_foundations/          
│   ├── 01_qubits_and_gates.ipynb
│   └── 02_statevector_and_sampler.ipynb
│
├── 02_advanced_circuits/    # Mapping algorithms to topology
│   ├── 01_transpiler_pass_managers.ipynb
│   └── 02_fractional_gates.ipynb
│
├── 03_pulse_and_control/    # Control planes & signal parsing
│   ├── 01_legacy_pulse_schedules.ipynb
│   └── 02_pulse_to_signals.ipynb
│
└── 04_hardware_and_noise/   # Open systems & physical simulations
    ├── 01_hamiltonian_solvers.ipynb
    └── 02_rf_microwave_noise_simulation.ipynb

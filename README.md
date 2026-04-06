from qiskit import QuantumCircuit, transpile
from qiskit_aer import Aer
from qiskit.visualization import plot_histogram
from qiskit.quantum_info import Statevector
import matplotlib.pyplot as plt

qc = QuantumCircuit(4, 4)
qc.h(0)
qc.cx(0, 1)
qc.measure([0, 1], [0, 1])

print("Quantum Circuit:")
print(qc.draw())

simulator = Aer.get_backend('aer_simulator')
compiled = transpile(qc, simulator)
job = simulator.run(compiled, shots=1000)
results = job.result()
counts = results.get_counts()

print("\nMeasurement Results:")
print(counts)
plot_histogram(counts)
plt.show()

qc2 = QuantumCircuit(2)
qc2.h(0)
qc2.cx(0,1)
state = Statevector.from_instruction(qc2)

print("\nStatevector:")
print(state)

from qiskit import QuantumCircuit
from qiskit.visualization import plot_bloch_multivector
from qiskit.quantum_info import Statevector
import matplotlib.pyplot as plt

qc = QuantumCircuit(1)
qc.h(0)

state = Statevector.from_instruction(qc)

plot_bloch_multivector(state)
plt.show()

print(state)
<img width="585" height="377" alt="image" src="https://github.com/user-attachments/assets/5dd596df-23f2-4966-88e0-07d25e656b21" />

	from qiskit import QuantumCircuit
from qiskit.visualization import plot_bloch_multivector
from qiskit.quantum_info import Statevector
import matplotlib.pyplot as plt

qc = QuantumCircuit(1)
qc.h(0)
qc.ry(3.14/4,0)

state = Statevector.from_instruction(qc)

plot_bloch_multivector(state)
plt.show()

print(state)
<img width="585" height="404" alt="image" src="https://github.com/user-attachments/assets/f7f1582b-d089-44a9-bf30-8438dfc24605" />
	from qiskit import QuantumCircuit, transpile
from qiskit_aer import Aer
from qiskit.visualization import plot_histogram
import matplotlib.pyplot as plt
import numpy as np
qc = QuantumCircuit(2, 2)
qc.h(0)
qc.cx(0, 1)
qc.h(1)
qc.x([0, 1])
qc.h([0, 1])
qc.measure([0, 1], [0, 1])

print("Grover circuit :")
print(qc.draw())

simulator = Aer.get_backend('aer_simulator')
compiled = transpile(qc, simulator)
job = simulator.run(compiled, shots=1000)
result = job.result()
counts = result.get_counts()
print("\nMeasurement results:", counts)
plot_histogram(counts)
plt.show()
<img width="512" height="646" alt="image" src="https://github.com/user-attachments/assets/641aaf4f-cf60-4dc7-9134-0282957c7edf" />
	import numpy as np
from qiskit import QuantumCircuit, transpile
from qiskit_aer import Aer
from qiskit.visualization import plot_histogram
import matplotlib.pyplot as plt
from math import gcd
from fractions import Fraction

N = 15
a = 2
if gcd(a, N) != 1:
    print("Factor Found Classically:", gcd(a, N))
else:
    n_count = 4
    qc = QuantumCircuit(n_count + 4, n_count)
    for q in range(n_count):
        qc.h(q)
    qc.x(n_count + 3)
    for q in range(n_count):
        qc.cx(q, n_count + (q % 4))

    def inverse_qft(circuit, n):
        for qubit in range(n // 2):
            circuit.swap(qubit, n - qubit - 1)
        for j in range(n):
            for m in range(j):
                circuit.cp(-np.pi / float(2 ** (j - m)), m, j)
            circuit.h(j)

    inverse_qft(qc, n_count)
    qc.measure(range(n_count), range(n_count))

    print("Shor Circuit:")
    print(qc.draw())

    simulator = Aer.get_backend('aer_simulator')
    compiled = transpile(qc, simulator)
    job = simulator.run(compiled, shots=1000)
    result = job.result()
    counts = result.get_counts()
    print("\nMeasurement results:", counts)
    plot_histogram(counts)
    plt.show()

    measured_value = max(counts, key=counts.get)
    decimal = int(measured_value, 2)
    print("\nMost Frequent Measurement (decimal):", decimal)
    frac = Fraction(decimal / (2 ** n_count)).limit_denominator(N)
    r = frac.denominator
    print("Estimated Period R =", r)

    if r % 2 != 0:
        print("r is odd, retry with different a")
    else:
        factor1 = gcd(a ** (r // 2) - 1, N)
        factor2 = gcd(a ** (r // 2) + 1, N)
        print("\nFactors found:", factor1, factor2)
<img width="673" height="1532" alt="image" src="https://github.com/user-attachments/assets/45e3f69a-c7aa-42d4-b527-af5806830be5" />


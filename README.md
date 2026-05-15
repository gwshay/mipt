# Measurement-induced entanglement transitions

[**Open the notebook**](mipt.ipynb) · [Simulation data](results/sweep.csv)

A periodic chain of qubits evolves under alternating two-qubit gates and local $Z$ measurements. The two circuits differ only in the gate ensemble. The notebook computes tripartite mutual information $I_3$ from von Neumann entanglement entropies in bits, following [Zabalo et al., Fig. 2](https://arxiv.org/abs/1911.00008).

Each left panel shows the crossing as the measurement probability $p_M$ varies. The right panel uses the same data with the horizontal axis rescaled by the fitted $p_c$ and $\nu$.

### Haar

![Haar circuit crossing and finite-size collapse](results/haar.png)

### Clifford

![Clifford circuit crossing and finite-size collapse](results/clifford.png)

The Clifford crossing at $p_c\simeq0.158$ is close to the published $0.154(4)$. The smaller Haar chains cross at $p_c\simeq0.192$, above the published $0.168(5)$. These estimates use an unweighted collapse fit. The Haar result is particularly sensitive to finite size, with $N=8,12,16$ here and $N=16,20,24$ in [the paper](https://arxiv.org/abs/1911.00008).

## Reproduce

Tested with Python 3.12. From the repository root, run

```sh
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab mipt.ipynb
```

Run all cells with `mode = "saved"` to check both simulators and redraw the figures from the CSV. Choose `"quick"` for a small test or `"full"` to repeat the sweep. New simulations write to `run/`.

Each trajectory starts in the all-zero state and runs for $4N$ gate layers. We average the final two readings just before measurement to include both bond patterns. The CSV reports the mean and standard error across trajectories. Each point uses 1,024 trajectories for Haar and 2,048 for Clifford.

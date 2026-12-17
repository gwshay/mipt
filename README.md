# Measurement-induced entanglement transitions

[**Open the notebook**](mipt.ipynb) · [Simulation data](results/sweep.csv)

A numerical reproduction of the tripartite mutual information (TMI) crossing and finite-size scaling collapse in [Zabalo et al., Fig. 2](https://arxiv.org/abs/1911.00008).

The notebook simulates a periodic qubit chain with alternating layers of Haar or Clifford gates and single-site $Z$ measurements. It computes $I_3$ from the von Neumann entanglement entropies of four equal regions and their unions.

Each left panel shows $I_3$ versus the measurement probability $p_M$. Each right panel shows the same data against $(p_M-p_c)N^{1/\nu}$, with $p_c$ and $\nu$ fitted separately for each ensemble.

### Haar

![Haar circuit crossing and finite-size collapse](results/haar.png)

### Clifford

![Clifford circuit crossing and finite-size collapse](results/clifford.png)

For Clifford circuits with $N=16,32,64,124$, the collapse fit gives $p_c\simeq0.160$ and $\nu\simeq1.29$. For Haar circuits with $N=8,12,16$, it gives $p_c\simeq0.192$ and $\nu\simeq0.95$.

[Zabalo et al., Table I](https://arxiv.org/abs/1911.00008) report $p_c=0.154(4)$ for Clifford and $0.168(5)$ for Haar. The smaller Haar chains here show a higher crossing. These finite-size fits use an unweighted variance across sizes. The exponent is sensitive to the fit window. Restricting the Clifford fit to $0.13\leq p_M\leq0.19$ gives $\nu\simeq1.21$ while $p_c$ stays near $0.16$.

## Reproduce

Tested with Python 3.12. From the repository root, run

```sh
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab mipt.ipynb
```

Run all cells with `mode = "saved"` to check both simulators and redraw the figures from the CSV. Choose `"quick"` for a small test or `"full"` to repeat the sweep. New simulations write to `run/`.

Each trajectory starts in the all-zero state and runs for $4N$ gate layers. We average the final two readings just before measurement to include both bond patterns. The CSV reports the mean and standard error across trajectories. Each point uses 1,024 trajectories for Haar and 2,048 for Clifford.

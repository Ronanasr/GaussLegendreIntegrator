# GaussLegendreIntegrator

Computes a triple integral with Gauss–Legendre quadrature: the moment of inertia I_z of the solid x + 2y + 3z ≤ 6 (x, y, z ≥ 0) with density ρ = x²yz.

![Top surface of the solid](solid_plot.png)

## Method

The limits of y and z depend on the outer variables, so each axis is mapped to [−1, 1] separately and the Jacobian is applied at every quadrature point. The number of points per axis is adjustable (default 5).

## Results

The exact value is I_z = 729/35 ≈ 20.828571.

| Points per axis | I_z | Relative error |
|---|---|---|
| 2 | 11.625000 | 44% |
| 3 | 22.914900 | 10% |
| 4 | 20.550857 | 1.3% |
| 5 | 20.828571 | about 10⁻¹⁵ |

Five points are enough because n-point Gauss–Legendre quadrature is exact for polynomials up to degree 2n − 1 in each variable.

## How to run

```bash
git clone https://github.com/Ronanasr/GaussLegendreIntegrator.git
cd GaussLegendreIntegrator
pip install numpy matplotlib jupyterlab
jupyter lab GaussLegendreIntegrator.ipynb
```

## License

MIT License, see [LICENSE](LICENSE).

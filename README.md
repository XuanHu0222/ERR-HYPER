# ERR-HYPER
On Asymptotic-Stress-Amplitude-Driven Phase Field Modeling of Crack Growth in Hyperelastic Continuum


## Installation

From the repository root, follow the command for your platform. If you need Conda, download the [Miniforge installer for your system](https://conda-forge.org/download/).

**Apple Silicon macOS (`osx-arm64`).** Create the environment from the pinned macOS builds.

```bash
conda env create --file env_macOS.yml
```

**Ubuntu on Intel or AMD (`linux-64`).** Create the environment with the Linux builds of DOLFINx, MPICH, real-valued PETSc, and the other scientific packages.

```bash
conda env create --file env_Ubuntu.yml
```

On either platform, activate the environment and register the Jupyter kernel.

```bash
conda activate fenicsx-env
python -m ipykernel install --user --name fenicsx-env --display-name "fenicsx-env"
```

Open a project notebook in JupyterLab or VS Code with the Jupyter extension and select the `fenicsx-env` kernel. Keep the `.xdmf` mesh files and their matching `.h5` files in the repository root alongside the notebooks.

Run this cell to check the DOLFINx version. The expected output is `0.10.0`.

```python
import dolfinx

print(dolfinx.__version__)
```

## Plane-strain validation of mode I crack growth

This example compares two phase-field formulations for mode I crack growth in an incompressible neo-Hookean strip. The strip has length $L_0$ and height $H_0 = L_0/4$. A horizontal notch extends $L_0/4$ from the left edge along the midline. To open the notch, the top edge moves upward while the bottom edge stays at zero vertical displacement. Sliding supports allow horizontal motion along both edges. More details can be found in section 5.1 of our paper ([Hu and Li (2026)](https://doi.org/10.1016/j.jmps.2026.106695)).

Both simulations use a mixed $Q_2/P_0$ discretization on quadrilateral elements. The displacement $\mathbf{u}$ and crack phase field $\phi$ use continuous biquadratic interpolation ($Q_2$), while the pressure $p$ is constant within each element ($P_0$).

![Notched strip dimensions, sliding supports, and vertical displacement around the open notch](figures/example_1_demo.png)

**Figure 1.** From left to right, the panels show the strip geometry, the prescribed boundary conditions, and the vertical displacement $u_2$ in the deformed strip.

### ASA-driven phase-field formulation

Our approach ([Hu and Li (2026)](https://doi.org/10.1016/j.jmps.2026.106695)) expresses the crack-driving force in terms of the asymptotic stress amplitude (ASA) at the crack tip. As the opening displacement increases, the crack extends from the notch tip along the strip's midline. The corresponding code is provided in [PE_mode1_sliding_boundary.ipynb](PE_mode1_sliding_boundary.ipynb) · 

![Crack phase field at three loading stages, with the crack tip advancing to the right of its initial position](figures/example_1_cracking.png)

**Figure 2.** The columns show the initial notch (a, d), the onset of crack growth (b, e), and subsequent propagation (c, f). The dashed line marks the initial tip position. Blue denotes intact material ($\phi = 0$) and red denotes fully fractured material ($\phi = 1$).

### SED-driven phase-field formulation

For the same strip geometry and loading, the notebook [PE_mode1_SED](PE_mode1_SED.ipynb) implements the mixed displacement–pressure–phase-field formulation of [Tian et al. (2022)](https://doi.org/10.1016/j.cma.2022.114933) In this formulation, the driving force is derived from local strain energy density (SED). 

## Plane-stress validation of mode I crack growth

This example uses the same incompressible neo-Hookean strip as the plane-strain example. The strip has length $L_0$, height $H_0 = L_0/4$, and a horizontal notch of length $L_0/4$ extending from the left edge. The bottom edge is fixed in both directions. The top edge moves upward and possibly right.

The in-plane displacement $\mathbf{u}$ and crack phase field $\phi$ use continuous biquadratic ($Q_2$) elements. The strip can change thickness as it deforms. For this material, incompressibility and the plane-stress condition give the pressure directly as $p = -\mu/(J^{\mathrm{2D}})^2$, where $\mu$ is the shear modulus and $J^{\mathrm{2D}}$ is the determinant of the in-plane deformation gradient. For more details, please refer to section 5.2 of [Hu and Li (2026)](https://doi.org/10.1016/j.jmps.2026.106695).

### ASA-driven phase-field formulation

Under vertical loading, the crack extends horizontally from the notch tip along the strip's midline. The ASA-driven simulation is available in [PS_mode1_clamped_boundary](PS_mode1_clamped_boundary.ipynb). 

![Horizontal crack growth in the reference strip and crack opening in the deformed strip](figures/example_2_cracking.png)

**Figure 3.** The crack phase field $\phi$ in (a, b) the reference configuration and (c, d) the deformed configuration.

### Crack-driving force under combined tension and shear

Our study also examines the same strip with a horizontal displacement applied to the top edge in addition to the vertical displacement. Under this mixed loading, the ASA driving force $\mathcal{H}$ is greatest below the notch axis, and the crack kinks downward.

![Directional driving force around the notch tip under combined loading, with the largest arrow pointing down and to the right](figures/example_2_driving_force.png)

**Figure 4.** The inset enlarges the region around the notch tip. Arrow orientation gives the direction in which $\mathcal{H}$ is evaluated, and color indicates its magnitude. The red arrow marks the direction of the maximum driving force.

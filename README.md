## Compressed Sensing Image Recovery (DCT + LASSO)

This project reconstructs grayscale images from partially observed pixels using blockwise Discrete Cosine Transform (DCT) bases and sparse regression (LASSO). It evaluates reconstruction quality versus the number of observed pixels and regularization strength, and applies simple post-processing (median filtering). Work is organized in `Project.ipynb`.

### Repository contents
- `Project.ipynb`: end-to-end notebook with all experiments
- `fishing_boat.bmp`, `nature.bmp`: test images
- `field_test_image.txt`: real-world field image with `NaN` gaps to inpaint
- `Compressed Sensing Image Recovery.pdf`: project brief/handout

### Environment
- **Python**: 3.9+ (tested with 3.11 on macOS)
- **Dependencies**:
  - `numpy`, `pandas`
  - `matplotlib`
  - `Pillow` (PIL)
  - `scikit-learn`
  - `scipy`
  - `jupyter` (to run the notebook)

Install a fresh environment and dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install --upgrade pip
pip install numpy pandas matplotlib pillow scikit-learn scipy jupyter
```

### Quick start
1. Place the repository files together so the notebook can load `fishing_boat.bmp`, `nature.bmp`, and `field_test_image.txt`.
2. Launch Jupyter and open the notebook:
   ```bash
   cd "/Users/briankim/Documents/Main/Junior Year/ECE580/Project 1"
   jupyter lab   # or: jupyter notebook
   ```
3. Run `Project.ipynb` top-to-bottom, or jump to the sections listed below.

### What the notebook does
- **Visualize inputs**: Displays `nature.bmp` and `fishing_boat.bmp` in grayscale.
- **Build DCT basis**: Generates orthonormal DCT basis chips for `k×k` blocks using functions like `basisChip` / `make_basis`. Stacks them into a `(k*k) × (k*k)` basis matrix.
- **Corrupt/sampling model**: Randomly keeps `S` pixels per `k×k` block (others set to `NaN`) to simulate compressive/partial observations. For real field data, pre-existing `NaN`s indicate missing samples.
- **Sparse reconstruction (LASSO)**: For each block, solves a LASSO regression on observed pixel positions to estimate sparse DCT coefficients, then reconstructs the block and inserts it back.
- **Post-processing**: Optionally applies a median filter (e.g., `size=3`) to reduce artifacts.
- **Metrics**: Computes MSE between original and reconstructed images; for field data, MSE is computed only over originally missing (`NaN`) pixels when applicable.
- **Parameter sweeps and maps**:
  - Vary `S` (e.g., 10–50) and compare MSE before/after median filtering.
  - Vary `λ` (alpha) over a log grid and plot MSE vs. regularization.
  - Cross-validation (`KFold`) to select `λ` per block; visualize maps of `log10(λ)` over the image grid.
  - Compare different block sizes (e.g., `k=8` and `k=16`).

### Key parameters (tune in notebook)
- **`k` (block size)**: 8 or 16 are typical. Larger `k` gives richer bases but higher cost.
- **`S` (observed pixels per block)**: controls sampling rate; higher `S` generally improves quality.
- **`λ` / `alpha` (LASSO regularization)**: sparsity strength; chosen manually, via sweeps, or by CV.
- **Median filter size**: e.g., 3×3. Helps reduce speckle/blocking artifacts.

### Files expected at runtime
- `fishing_boat.bmp` and `nature.bmp` in the same directory as `Project.ipynb`.
- `field_test_image.txt` as a CSV-like grid of floats where `NaN` marks missing pixels.

### Reproducing major figures
- **S vs MSE curves**: Run the cells that iterate `S_values = [10, 20, 30, 40, 50]` and plot MSE for reconstructed images with/without median filtering.
- **λ sweep**: Execute the block that loops over `lambda_values = np.logspace(...)` and plots MSE vs `λ` (log-scale) for a random block.
- **CV-selected λ maps**: Run sections using `KFold` or `LassoCV` to build per-block `log10(λ)` heatmaps.
- **Field image inpainting**: Run the sections that load `field_test_image.txt`, show cyan `NaN` mask, reconstruct only missing pixels, and compare filtered results.

### Troubleshooting
- **ConvergenceWarning from scikit-learn**: If LASSO does not converge:
  - Increase `max_iter` (e.g., `max_iter=50000`).
  - Try a slightly larger `alpha` (λ).
  - Ensure observed pixel counts `S` are not too small for the chosen `k`.
- **Memory/Speed**: Bigger `k` or exhaustive CV can be slow. Reduce image size, limit `S_values`, or shrink the `lambda_values` grid while iterating.
- **Different images**: Replace the `.bmp` paths, keeping grayscale conversion, or adapt loading code for color with per-channel processing.

### Notes
- Reconstructions assume blockwise independence and DCT sparsity. Boundary blocks not divisible by `k` are typically skipped.
- This notebook uses `Lasso` and `LassoCV` from `scikit-learn` and simple median filtering from `scipy` for clarity and reproducibility.

### Acknowledgments
- Prepared for ECE 580 — Project 1: Compressed Sensing Image Recovery.

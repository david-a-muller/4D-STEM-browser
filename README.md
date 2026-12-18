# 4D-STEM Browser

A lightweight viewer for exploring 4D-STEM data sets. It's mainly intended for my Nanocharacterization class: students can open and work with data sets in a web browser without installing any code. Everything runs in a single `index.html` file, and data is processed locally in the browser. Nothing is uploaded.

**Live version: [https://david-a-muller.github.io/4D-STEM-browser/](https://david-a-muller.github.io/4D-STEM-browser/)**. Or download `index.html` and open it in any modern browser.

## What it does

The window has two panels:

- **Diffraction pattern** (left) shows the pattern at the selected probe position, or the mean or max pattern over the scan. A detector drawn on it can be a **point, circle, annulus or rectangle**. Drag the detector to move it and drag its edge to resize it.
- **Virtual image** (right) is the image formed by that detector. Click or drag in it to choose the probe position, or draw a rectangle to average patterns over a region.

Keyboard: **W A S D** nudge the detector by one pixel, and **I J K L** (or the arrow keys) move the probe, or the averaging box in Rectangle mode. Hold **Shift** to move 5 pixels per press.

### Imaging modes

- **Integrated intensity**: virtual bright-field, annular dark-field and dark-field images from any detector shape.
- **Centre of mass**: CoM x, CoM y and |CoM|.
- **iDPC**: the integrated CoM field, giving the projected phase. It includes a curl-minimising fit for the detector–scan rotation and flip.
- **Tilt-corrected bright field (tcBF)**: each bright-field pixel's image is shifted back by Δf·θ and the shifted images are summed, with optional upsampling. A cross-correlation fit estimates the defocus and the detector rotation. **Refine Δf** then finds the defocus that makes the ACBF reconstruction sharpest. Because it corrects the full contrast transfer, it is not biased by crystal periodicity the way the shift fit is, and the result is used for both tcBF and ACBF. **Refine step** is for when the scan step calibration is uncertain. It finds the step (searching 0.6–1.6× the current value) that gives the sharpest ACBF image, keeping Δf fixed at the value in the Optics row. It needs a non-zero Δf, since an in-focus dataset carries no step information, and Δf should be close to right: the image shifts depend on Δf ÷ step, so an error in Δf shows up as a proportional error in the step.
- **Aberration-corrected bright field (ACBF)**: tcBF plus correction of each pixel's residual contrast-transfer phase (defocus and Cs), combined with a regularised (Wiener) inverse. The result is a phase image whose transfer has no zero crossings out to 2α.

### Iterative ptychography (single slice)

A panel below the views runs a single-slice ptychographic reconstruction in the browser on the loaded dataset. Use **Start iterative reconstruction**, **Pause** and **Reset**. It shows the object phase, the object amplitude, the probe amplitude (or several probe modes for mixed-state reconstructions), and the data error versus iteration.

- **Algorithm:** mini-batch least-squares updates. In each batch the object is updated by O += β·Σ P*Δψ / (Σ|P|² + δ). The probe update is accumulated over each full sweep. Both stay stable for the dense, highly overlapping scans typical of 4D-STEM.
- **Parallel:** the scan is split into spatial stripes processed by Web Workers, one per CPU core by default (the **workers** setting). Each worker keeps its own patterns and receives only its strip of the object each batch. It runs on any modern browser, including GitHub Pages, with no special server setup.
- **Mixed states:** 1–4 probe modes are kept orthogonal, and each mode's share of the power is shown.
- **Starting probe:** built from the Optics settings (Aperture α, beam energy, Δf, Cs, mrad/px, scan step, rotation and flip). The starting defocus matters, so run **Fit Δf** / **Refine Δf** first.
- **Sub-pixel scan positions** are handled by shifting the probe with a Fourier phase ramp.
- **Use dark field:** on by default. Unticked, only the bright-field disk is fitted, as in tcBF and ACBF, so you can compare the two. The **power spectrum** inset on the phase marks 2α/λ with a dashed circle. Bright-field-only reconstructions stop at that circle, while the full detector carries reflections out to the edge of the frame (the object-pixel Nyquist frequency, λ ÷ 2 × the window's angular radius). Hover over the inset to read |g| and the d-spacing.
- **Detector window:** *fit* uses the largest power-of-2 window inside the detector. *Pad* covers the whole detector and treats the extra pixels as unmeasured. Padding gives finer object pixels (λ ÷ the window's angular size) but runs about 4× slower.
- **Saving:** **Save…** exports the result once at least one iteration has run, at any point (paused or finished).
  - **Content:** all panels side by side, or one panel: phase, amplitude, probe(s), power spectrum, or error vs iteration.
  - **Formats:** PNG; PDF with a caption recording the dataset, iteration count, final error, window, object pixel size and optics; CSV or NumPy `.npy` with the raw values.
  - **Complex object + probe:** saves `*_object_complex.npy` (complex64, cropped to the scanned area) and `*_probe_complex.npy` (complex64, modes × N × N). Load them with `numpy.load()`.

The tcBF and ACBF modes are based on:

> D. Ma, G. Li, D. A. Muller, S. E. Zeltmann (2026). *Information in 4D-STEM: Where it is, and How to Use it.* Ultramicroscopy **283**, 114351. https://doi.org/10.1016/j.ultramic.2026.114351

ACBF here uses the weak-phase-object approximation and corrects only defocus and spherical aberration.

### Display and export

- A narrow intensity histogram beside each view, with a colour bar, the contrast limits marked, and the raw maximum and minimum above and below it. Drag the blue limit lines up or down (or click near one) to set the contrast.
- Linear, square-root and log scaling, percentile contrast sliders, several colour maps, and a choice of sharp pixels or smooth interpolation.
- A **power spectrum** inset for the virtual image. Hovering over it reads out the spatial frequency and d-spacing.
- **Save** as PNG, as PDF with a caption recording the detector and imaging settings, or as CSV holding the raw values.
- **Copy detector as NumPy code** reproduces the current virtual image in Python.
- **Save dataset (HDF5)…** writes the whole loaded 4D dataset, in its original data type, with its calibration. It uses the EMD 1.0 / emdfile layout that `py4DSTEM.save()` writes, so the file opens directly in [py4D-browser](https://github.com/py4dstem/py4D-browser) and with `py4DSTEM.read()`. The file is written directly in the browser, with no extra library or internet connection. This app restores the Optics settings when it reopens the file.
  - `/datacube_root/datacube/data`: the data, indexed [Rx, Ry, Qx, Qy] = [scan row, scan col, k row, k col]. `dim0`–`dim3` hold the axis vectors.
  - `/datacube_root/metadatabundle/calibration` (a py4DSTEM `Calibration`):
    - `R_pixel_size` (scan step, Å);
    - `Q_pixel_size` (Å⁻¹, or mrad without a beam energy);
    - `QR_rotation_degrees`, `QR_flip`;
    - `qx0_mean`/`qy0_mean` (BF-disk centre);
    - `convergence_semiangle_mrad`.
  - `/datacube_root/metadatabundle/acquisition`: the rest of the Optics row:
    - beam energy, wavelength, mrad/px, Δf (Kirkland convention: positive = underfocus), Cs;
    - BF-disk radius, scan and detector shape, and the source name.

  In Python: `dc = py4DSTEM.read(name)`, or with h5py `f["datacube_root/datacube/data"][()]`. When you open py4DSTEM files from other sources, the app also reads their `R_pixel_size`/`Q_pixel_size` (Å, nm, Å⁻¹ or mrad), rotation and flip.

## Supported file formats

| Format | Notes |
|---|---|
| HDF5 / EMD / py4DSTEM (`.h5`, `.hdf5`, `.emd`) | Lists the 2D, 3D and 4D datasets so you can choose one. Diffraction patterns can be non-square. The file is searched for pattern- and scan-shape metadata, in attributes or small datasets: e.g. `detector_shape`, `x_/y_pixels_in_detector` (NeXus/Dectris), py4DSTEM's `Q_Nx`/`Q_Ny` and `R_Nx`/`R_Ny`, and `scan_shape`. That metadata picks the layout and fills in the pattern rows × cols and scan rows × cols, which you can edit. Supported layouts: scan × pattern (the default, e.g. 4D (scan rows, scan cols, k rows, k cols)); a list of frames; flattened patterns (one row of rows × cols values per scan position); and patterns stored first, which are transposed on loading. The dialog warns when the metadata and the dataset shape disagree. Needs an internet connection the first time, because the HDF5 reader (h5wasm) loads from a CDN. |
| MATLAB `.mat` | v5/v7 files (the default `save`, compressed or not) are read directly. v7.3 files are HDF5 and use the same reader as HDF5 (needs the CDN the first time). Lists the 3D and 4D numeric variables. Sizes are shown as MATLAB's `size(A)`, and patterns appear as `imagesc(A(:,:,i,j))` would show them. Choose the dimension order: detector first (k rows, k cols, scan rows, scan cols), the usual MATLAB layout; scan first; or detector first with scan x before y. The app guesses the order from which pair of dimensions is square. A 3D array is read as (k rows, k cols, frames), and you enter the scan shape. Cell arrays, structs and the imaginary part of complex data are not read. |
| TIFF stacks (`.tif`, `.tiff`) | One diffraction pattern per page. Uncompressed, LZW or deflate; ImageJ stacks work. You enter the scan shape. |
| EMPAD `.raw` | 128×130 float32 frames, with the two metadata rows dropped. The scan size is read from file names like `scan_x256_y256.raw`. Other raw binary layouts can be set up by hand. |
| NumPy `.npy` | 3D or 4D, C-ordered arrays. |

### File size

The whole dataset is held in the browser's memory, so the limit depends on the format, the browser and the free memory:

| Format | Memory needed while loading | Hard limit |
|---|---|---|
| NumPy `.npy`, EMPAD / raw binary | about 1× the file size | none beyond the browser's single-block limit |
| TIFF stacks | about 2× | as above |
| MATLAB `.mat` (v5/v7) | about 3× | as above |
| HDF5 / EMD / py4DSTEM, MATLAB v7.3 | about 3× | the dataset must be under about 3.5 GB: the HDF5 reader is a 32-bit WebAssembly build, which can address at most 4 GB |

- **Browser limits:** Chrome and Edge allow single blocks of tens of GB, so there the free RAM is what limits you. Firefox caps a single block at 8 GB. Safari is more restrictive.
- **On loading:**
  - Before reading, the app checks that it can allocate the data and refuses files over the HDF5 limit.
  - It asks before loading anything that needs more than 2 GB.
  - If the browser runs out of memory part-way, it says so instead of failing silently.
- **On saving (HDF5):** the writer hands the data to a Blob, so the browser makes about one more copy of the dataset, in memory or in temporary disk space.
  - Above 2 GB the save dialog warns about this, and before writing the app checks that it can allocate a block of that size.
  - If saving fails, the app says so. Safari and mobile browsers cap a single file well below Chrome and Edge, so for very large datasets bin or crop the scan first, or save from py4DSTEM.
  - The HDF5 write limit is the browser's, not the 3.5 GB read limit above: the writer does not use the WebAssembly library.
- **What fits:** for comfortable work, especially with tcBF, ACBF and ptychography, keep files to a few GB. A 256×256 scan of 128×128 float32 patterns is 4 GB, so save it as `.npy` or EMPAD `.raw` (not HDF5), or bin it first, e.g. `dc.bin_Q(2)` in py4DSTEM.

## Demo data sets

Simulated data sets can be loaded from the **Load demo data** menu:

Each demo is numbered in the menu, and the number is shown in the header once it is loaded.

1. **WS₂ monolayer**, 80 kV, 21.4 mrad (ptychography conditions). W and S vacancies are included.
2. **WS₂ monolayer**, 80 kV, 11 mrad: a lattice of partially overlapping disks.
3. **WS₂ monolayer**, 80 kV, 21.4 mrad, 20 nm underfocus, for tcBF and ACBF.
4. **WSe₂ monolayer, in focus, noise-free**, 80 kV, 12 mrad, 0.1 Å scan step over about two unit cells. Click around the virtual image to watch the overlap regions between the central and first-order disks change intensity with probe position.
5. **WSe₂ monolayer, 50 nm underfocus, 21.4 mrad**, noise-free, with the same scan as the in-focus WSe₂ demo. The bright-field disk becomes a Ronchigram: a magnified shadow image of the atomic lattice that slides across the disk as the probe moves. The aperture is larger than WSe₂'s 14.7 mrad Bragg angle so the first-order disks cover the whole central disk. With a smaller aperture, the unoverlapped centre of the disk has nothing to interfere with and shows no shadow.
6. **Single W atom**, noise-free, with the probe 200 Å underfocus. Try tcBF, ACBF and the Δf fit.
7. **Two single W atoms**, noise-free: one in the focal plane and one 20 nm below it. This shows depth sectioning with tcBF and ACBF.
8. **Polycrystal**: two grains rotated 30° in plane, a vacuum hole, and an amorphous inclusion with an electrostatic field around it.
9. **Twisted bilayer WS₂**: two WS₂ layers twisted by 9.4° about a common W column, 6.2 Å apart. It uses the conditions of demo 3: 80 kV, 21.4 mrad, 20 nm underfocus, 0.4 Å step, 5×10⁵ e per pattern. The scan is 96 × 96 (38.4 Å), so it covers about two moiré periods (≈19 Å). It is computed by multislice: transmit through the top layer, Fresnel-propagate 6.2 Å, transmit through the bottom layer. The vacancies are in the top layer only. Type Δf = 200 or use Refine Δf, then view it in tcBF or ACBF.

The WS₂, WSe₂ and single-atom data sets are wave-optical simulations: probe × phase-object transmission, with Fresnel propagation between slices where there are two. Each is computed on a grid twice as fine as the detector sampling (0.2 Å) and then cropped to the detector, so the atoms can be sharp (Gaussian σ = 0.25 Å) without aliasing. That leaves real information beyond the bright-field limit for ptychography to recover. They are teaching examples, not quantitative simulations: no thermal diffuse scattering, no tabulated atomic potentials, no partial coherence.

## Conventions

- Detector and image coordinates are x = column and y = row.
- Defocus follows the Kirkland sign convention: Δf > 0 is underfocus, with χ = πλk²(½Csλ²k² − Δf).
- Detector calibration: enter the probe's **Aperture α (mrad)** and the browser sets mrad/px = α ÷ the bright-field disk radius. The radius is measured where the azimuthally averaged mean pattern falls halfway between the disk plateau and the background, and is shown next to the field. You can also type mrad/px directly; the two stay in sync.
- The detector rotation is the angle from detector axes to scan axes. The optional flip transposes the detector axes before rotating.

## Authors

Written by David A. Muller together with Claude (Anthropic).

## License

MIT License: see [LICENSE](LICENSE). If you use the tcBF or ACBF modes in published work, please cite the Ultramicroscopy paper above.

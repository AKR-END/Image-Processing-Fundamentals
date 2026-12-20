# Images as Arrays · Color, Contrast and Compositing

How do operations on individual color channels change an image? [The notebook](code.ipynb) starts with reading and writing arrays, compares grayscale conversions and builds a foreground composite.

## Try a comparison

Open [the sample images](image/) and choose a scene with both bright and dark regions. Compare equal channel weights with a weighted grayscale conversion. Inspect shadows and highlights after adjusting contrast. The [video clip](video/blocks.mp4) provides a short sequence for frame operations.

Keep the kernel at the repository root so `image/` and `video/` resolve. Write modified samples to a separate output folder to keep the reference images intact.


## Open the notebooks

Run from the repository root in a fresh environment. Select the project kernel in JupyterLab.

```bash
python -m pip install -r requirements.txt
jupyter lab code.ipynb
```

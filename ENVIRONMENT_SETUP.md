# Environment Setup Guide

## ✅ Environment Created Successfully!

Your Python virtual environment has been created and all dependencies have been installed.

## Quick Start

### Activate the Environment

**On macOS/Linux:**
```bash
source venv/bin/activate
```

**On Windows:**
```bash
venv\Scripts\activate
```

### Launch Jupyter Notebook

Once the environment is activated, you'll see `(venv)` in your terminal prompt. Then run:

```bash
jupyter notebook
```

This will open Jupyter in your browser. Navigate to `retail_sales_forecasting.ipynb` and start running the cells!

### Deactivate Environment

When you're done, deactivate the environment:

```bash
deactivate
```

## Installed Packages

The following packages have been installed:
- ✅ pandas (data manipulation)
- ✅ numpy (numerical computing)
- ✅ matplotlib (visualization)
- ✅ seaborn (statistical visualization)
- ✅ scikit-learn (machine learning)
- ✅ jupyter (notebook environment)
- ✅ notebook (Jupyter notebook server)
- ✅ ipykernel (Jupyter kernel)

## Verification

To verify everything is working:

```bash
# Activate environment
source venv/bin/activate

# Check Python version
python --version

# Check installed packages
pip list

# Launch Jupyter
jupyter notebook
```

## Troubleshooting

If you encounter any issues:

1. **Make sure you're in the project directory:**
   ```bash
   cd /Users/admin/Desktop/projects/IITM_Project1
   ```

2. **Reinstall packages if needed:**
   ```bash
   source venv/bin/activate
   pip install -r requirements.txt
   ```

3. **Check Python version (should be 3.8+):**
   ```bash
   python --version
   ```

## Next Steps

1. Activate the environment
2. Launch Jupyter Notebook
3. Open `retail_sales_forecasting.ipynb`
4. Run all cells to execute the analysis
5. Review the results and insights!

---

**Status:** ✅ Ready to use!
**Environment Location:** `./venv/`
**Python Version:** 3.11.9

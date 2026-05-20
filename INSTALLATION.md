# Installation & Setup Guide

## Quick Start (3 Steps)

### 1. Install Dependencies
```bash
cd "Real World Data Project"
pip install -r requirements.txt
```

### 2. Open Jupyter
```bash
jupyter notebook IBM_Stock_Analysis.ipynb
```

### 3. Run Analysis
- Click the play (▶) button or press `Shift+Enter` to execute cells
- All visualizations will be generated automatically
- Results saved to `Output/` folder

---

## Detailed Requirements

### Create Virtual Environment (Optional but Recommended)
```bash
# Create virtual environment
python -m venv venv

# Activate it
# On Windows:
venv\Scripts\activate
# On Mac/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Requirements Breakdown
| Package | Version | Purpose |
|---------|---------|---------|
| pandas | ≥3.0.2 | Data manipulation & analysis |
| numpy | ≥2.4.4 | Numerical computing |
| scikit-learn | ≥1.8.0 | Machine learning models |
| matplotlib | ≥3.10.9 | Visualizations |
| seaborn | ≥0.13.2 | Statistical plots |
| jupyter | ≥1.1.1 | Notebook interface |
| jupyterlab | ≥4.5.7 | Advanced notebook editor |
| scipy | ≥1.17.1 | Scientific computing |

---

## Troubleshooting

### Issue: "ModuleNotFoundError: No module named 'pandas'"
**Solution**: Make sure requirements are installed
```bash
pip install -r requirements.txt
```

### Issue: "jupyter: command not found"
**Solution**: Install jupyter
```bash
pip install jupyter jupyterlab
```

### Issue: Port 8888 already in use
**Solution**: Use different port
```bash
jupyter notebook --port=8889
```

### Issue: "No such file or directory: IBM_Stock_1980_2025.csv"
**Solution**: Ensure CSV is in the project root directory
```
Real World Data Project/
├── IBM_Stock_1980_2025.csv  ← Should be here
├── IBM_Stock_Analysis.ipynb
└── Output/
```

---

## System Requirements

- **Python**: 3.8 or higher
- **RAM**: 2GB minimum (4GB+ recommended)
- **Disk Space**: 100MB for dataset + outputs
- **OS**: Windows, Mac, or Linux

---

## Verification

Run this to verify all requirements are installed correctly:
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.ensemble import RandomForestRegressor, GradientBoostingRegressor
from sklearn.linear_model import LinearRegression
print("✅ All requirements installed successfully!")
```

---

## Next Steps

1. ✅ Install requirements: `pip install -r requirements.txt`
2. ✅ Open notebook: `jupyter notebook IBM_Stock_Analysis.ipynb`
3. ✅ Run all cells
4. ✅ View outputs in `Output/` folder
5. ✅ Read detailed findings in `README.md`

---

**Need Help?**
- Check the main `README.md` for detailed documentation
- Review `IBM_Stock_Analysis.ipynb` for code comments
- Check output CSV files for raw results

**Analysis Date**: May 20, 2026  
**Status**: Ready to Run ✅

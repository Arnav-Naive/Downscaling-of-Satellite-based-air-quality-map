# Downscaling of Satellite-Based Air Quality Map Using AI

This project implements an AI-powered approach to downscale satellite-based air quality data (specifically NO₂ levels) to finer spatial resolutions using machine learning techniques.

## Project Overview

Satellite data provides valuable insights into air quality but often lacks the spatial resolution needed for detailed analysis. This project uses Random Forest regression to downscale coarse satellite NO₂ measurements to higher resolution maps by incorporating ground truth data and auxiliary variables.

## Features

- Data preprocessing and merging of satellite and ground truth datasets
- Feature engineering with environmental variables (temperature, humidity, population density, proximity to roads)
- Random Forest model training and validation
- Cross-validation for robust performance assessment
- Spatial mapping of predicted NO₂ levels using GeoPandas
- Visualization of results and data distributions
- Independent validation on separate test data

## Dependencies

- pandas
- numpy
- scikit-learn
- geopandas
- matplotlib

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
```

2. Create a virtual environment:
```bash
python -m venv .venv
```

3. Activate the virtual environment:
- On Windows: `.venv\Scripts\activate`
- On macOS/Linux: `source .venv/bin/activate`

4. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Run the main script to train the model and generate predictions:

```bash
python main2.py
```

The script will:
1. Load and preprocess the data
2. Train a Random Forest model
3. Validate the model performance
4. Generate fine-resolution NO₂ maps
5. Display visualizations

## Data

The project uses mock datasets for demonstration:
- `mock_satellite_data.csv`: Coarse satellite NO₂ measurements
- `mock_ground_truth.csv`: Ground-based NO₂ measurements
- `mock_independent_data.csv`: Independent validation data

## Results

The model achieves:
- Training RMSE: ~11.5
- Training R²: ~0.86
- Cross-validated RMSE: ~10.9

*Note: Results may vary based on the specific dataset used.*

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the [MIT License](LICENSE).
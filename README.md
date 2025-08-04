# Cellular Network Performance Analysis - Bihar Study

A comprehensive Python-based analysis of cellular network performance across Bihar, India using Software Defined Radio (SDR) technology and advanced data science techniques.

## Project Overview

This project analyzes over 16,830 network measurements collected across 20 localities in Bihar, India. The study evaluates the performance of four different network technologies (3G, 4G, 5G, and LTE) using multiple Software Defined Radio devices including BB60C spectrum analyzer, srsRAN, and BladeRFxA9. The analysis provides insights into network performance variations across different geographic locations and time periods.

The dataset was collected using a sophisticated hardware setup involving a Valve Steam Deck gaming system running DragonOS, integrated with various SDR devices and Spike LTE Analysis tools. This setup enabled comprehensive signal measurement and analysis across the Bihar region, providing valuable data for network optimization and infrastructure planning.

## Technical Implementation

The analysis pipeline is built entirely in Python and consists of several key components. The data processing begins with comprehensive quality assessment, examining missing values, duplicates, and outliers across all variables. The preprocessing stage includes timestamp parsing, geographic coordinate validation, categorical encoding, and feature engineering to create derived variables for deeper analysis.

Statistical analysis forms a core part of the project, implementing ANOVA testing for network type comparisons, correlation analysis for understanding variable relationships, and anomaly detection using Z-score methods. The visualization component generates over 15 different types of plots including correlation heatmaps, network performance boxplots, geographic heatmaps, temporal analysis charts, and device comparison plots.

## Key Findings and Results

The analysis revealed excellent data quality with zero missing values and no duplicate records, indicating robust data collection procedures. Network performance analysis showed significant differences between technologies, with 5G demonstrating superior throughput and lower latency compared to 3G networks. Geographic analysis identified performance variations across localities, with urban centers generally showing better performance metrics.

Temporal analysis revealed interesting patterns in network performance throughout the day, with peak performance periods occurring during specific hours. The study also validated the consistency of measurements across different SDR devices, confirming the reliability of the hardware setup and measurement procedures.

## Repository Structure

The repository contains the main analysis pipeline in a comprehensive Python script that handles all aspects of data processing, analysis, and visualization. The raw dataset is included along with generated visualizations, processed data files, and detailed analysis reports. All dependencies are clearly documented to ensure reproducibility of the analysis.

## Data Quality and Methodology

One of the project's strengths is its exceptional data quality. The dataset contains no missing values across any variables and no duplicate records, representing a complete and clean foundation for analysis. Outlier analysis identified some variations in throughput measurements, which likely reflect real-world network performance variations rather than data quality issues.

The methodology employs industry-standard statistical techniques including hypothesis testing, correlation analysis, and anomaly detection. Feature engineering creates additional variables for time-based analysis, geographic distance calculations, and categorical performance groupings.

## Applications and Impact

This analysis provides valuable insights for telecommunications infrastructure planning and optimization. The findings can inform decisions about network upgrades, geographic coverage expansion, and capacity planning based on temporal usage patterns. The methodology demonstrates how SDR technology can be effectively used for comprehensive network performance assessment.

The project serves as a complete example of applied data science in telecommunications, showcasing end-to-end pipeline development from data collection through analysis to actionable insights. The modular code structure makes it adaptable for similar network analysis projects in other regions or with different datasets.

## Getting Started

To run this analysis, you need Python 3.8 or higher with several data science libraries including pandas, numpy, matplotlib, seaborn, scipy, scikit-learn, plotly, and openpyxl. Simply clone the repository, install the required dependencies, and execute the main analysis script. The pipeline will automatically process the data, generate visualizations, and produce summary reports.

The analysis generates multiple output files including cleaned datasets, visualization plots saved as high-resolution images, and comprehensive text reports summarizing key findings and recommendations. All outputs are automatically organized and saved for easy review and presentation.

## Future Development

The project framework is designed to be extensible for additional analysis types or datasets. Future enhancements could include predictive modeling for network performance forecasting, integration with real-time data streams, or expansion to cover additional geographic regions. The modular architecture supports easy modification and enhancement of individual analysis components.

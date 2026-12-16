LDS7003M - Predicting Nightly Airbnb Prices in Edinburgh
------------------------------------------------------------------

Group project for LDS7003M (Artificial Intelligence and Machine Learning, Component 2).
Supervised regression: predict the advertised nightly "price" (GBP) of Edinburgh Airbnb listings.

Dataset: Inside Airbnb, Edinburgh, Detailed Listings, snapshot 19 September 2026 (CC BY 4.0).
https://insideairbnb.com/get-the-data/


REPOSITORY STRUCTURE
-------------------------------------------------------------------
Airbnb_Edinburgh_Price_Regression.ipynb   Full analysis (single notebook)
requirements.txt                          Python dependencies
data/listings.csv.gz                      Dataset (downloaded automatically if missing)
outputs/                                  Tables (.csv) saved by the notebook
outputs/figures/                          Figures (.png) saved by the notebook


HOW TO RUN
--------------------------------------------------------------------
1. Install Python 3.10 or later.
2. Install dependencies:
       pip install -r requirements.txt
3. Start Jupyter:
       jupyter notebook
   and open Airbnb_Edinburgh_Price_Regression.ipynb
4. Run Kernel -> Restart & Run All.

Notes:
- Runtime: about 14-15 minutes (hyperparameter tuning takes about 11 of these).
- Quick test: set FAST_MODE = True in Section 0 to use smaller search grids.
  Final results use FAST_MODE = False.
- Data: data/listings.csv.gz is included. If it is missing, the notebook downloads it.
  If the download fails, save the Edinburgh "Detailed Listings" file manually as
  data/listings.csv.gz and re-run.
- Reproducibility: RANDOM_STATE = 42.
- Outputs are written to outputs/ and outputs/figures/.


TESTED ENVIRONMENT
----------------------------------------------------------------------
Python 3.11.9, pandas 3.0.3, numpy 2.4.6, scikit-learn 1.8.0
(the notebook requires scikit-learn >= 1.4).


NOTEBOOK SECTIONS
-----------------------------------------------------------------------
1  Scenario and dataset selection
2  Data exploration and pre-processing (cleaning, feature engineering, split, EDA, pipeline)
3  Model development with k-fold cross-validation
4  Feature selection with RFE
5  Hyperparameter tuning
6  Final hold-out evaluation and feature importance
7  Critical analysis (error and fairness audit)
8  Domain application, impacts and ethical considerations
9  Limitations
   References


TEAM MEMBERS
------------------------------------------------------------------------
Akshay Kumar, Rohith Pasumarthi, Shiva Peri  reddy challa, AkashUday mittapalli

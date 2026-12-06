# Predicting Datsun 240Z Auction Prices on Bring a Trailer

CS 441 (Applied Machine Learning) final project, Fall 2026, UIUC.
Carlos Zhang and Haoqing Wang.

The project estimates the sold price of a Datsun 240Z auction on Bring a Trailer from the listing details and the listing description.

## Files

| File | What it is |
|---|---|
| `bat_240z_price_model.ipynb` | Round 1: sales from 2022 to 2026, keyword features and title TF-IDF, one validation year |
| `bat_240z_price_model_round2.ipynb` | Round 2: sales from 2015 to 2026, TF-IDF and LSA embeddings of the description, three validation years |
| `bat_240z_data_card.md` | Data card: source, collection method, every column, and known limits |

Both notebooks are saved with their outputs, so the tables and figures can be read without running them.

## Data

The data files are kept private because they were collected from Bring a Trailer listings. The data card describes them. To run a notebook, the matching CSV file has to be in the same folder as the notebook.

## Requirements

Python 3 with pandas, NumPy, scikit-learn, Matplotlib and SciPy. The saved outputs were produced with scikit-learn 1.9.1.

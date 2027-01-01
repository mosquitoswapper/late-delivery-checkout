# Data

The notebook looks for the Olist CSV files in this folder. If they are not here, it downloads them from Kaggle automatically.

To use a local copy, download the dataset from https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce and place these files here:

- olist_orders_dataset.csv
- olist_order_items_dataset.csv
- olist_order_payments_dataset.csv
- olist_products_dataset.csv
- olist_customers_dataset.csv
- olist_sellers_dataset.csv

Optionally, add `municipios.csv` and `estados.csv` from https://github.com/kelvins/Municipios-Brasileiros (folder `csv/`). Without them, the notebook reads both files from that repository directly.

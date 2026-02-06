# Web Scraping South Tangerang Food Prices

This project aims to retrieve daily food price data from the **Strategic Food Price Information Center (PAGAR) of South Tangerang City**.

The collected data includes prices for various food commodities across different markets in the South Tangerang region over a specified time range (defaulting to the last 5 years).

## Description

The script (`collect_data.ipynb`) operates by:

1.  Accessing the [PAGAR Tangsel](https://pagar.tangerangselatankota.go.id/tabel-harga/daerah) website.
2.  Retrieving the list of markets and a dynamic CSRF token.
3.  Iterating through each market and each year within the defined date range.
4.  Downloading daily price data.
5.  Cleaning the data and converting formats.
6.  Filling in missing dates with empty values to ensure time-series continuity.
7.  Saving the final result into a CSV file.

## Prerequisites

- Python 3.9 or newer.
- Python libraries listed in `requirements.txt`.

## Installation

1.  **Clone the repository** (if using git) or download this project folder.
2.  **Create a Virtual Environment** (recommended):
    ```bash
    python3 -m venv .venv
    source .venv/bin/activate  # Mac/Linux
    # .venv\Scripts\activate   # Windows
    ```
3.  **Install Dependencies**:
    Run the following command to install the required libraries:
    ```bash
    pip install -r requirements.txt
    ```

## Usage

1.  Ensure the virtual environment is active.
2.  Run the Jupyter Notebook:
    ```bash
    jupyter notebook collect_data.ipynb
    ```
    Or if using VS Code, simply open the `collect_data.ipynb` file and run the cells.
3.  The script will start scraping. This process may take some time depending on your internet connection and the amount of data being retrieved.
4.  Once finished, the output file will be saved as `harga_pangan_tangsel.csv` (or another name specified in the script).

## Output Data Structure

The generated CSV file (`harga_pangan_tangsel.csv`) contains the following columns:

- `Pasar`: Market Name (e.g., Pasar Ceger, Pasar Ciputat).
- `Kategori`: Commodity Category (e.g., Rice, Meat).
- `Komoditas`: Item Name (e.g., Premium Rice (kg)).
- `Tanggal`: Date of price recording (format `dd/mm/yyyy`).
- `Harga`: Price in Rupiah (integer).

## Disclaimer

This project is created for educational and data analysis purposes. The use of scraped data must comply with the data usage policy of the source website. The structure of the source website may change at any time, which might require adjustments to this script.

## Author

[Rahmat Sugiarto](https://github.com/rahmatsugiarto)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

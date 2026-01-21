Project Structure
The project consists of two main files located in the root directory:
ReadExcel.py: The Python script used to process the game logic.
Graphic.xlsx: The Excel database containing letters and categories.
Execution Script (ReadExcel.py)
python
import pandas as Data

# Loading the database
Excel = Data.read_excel(r'Graphic.xlsx')

# Listing available themes (skipping the first column 'Stop!')
stop_temas = Excel.columns.tolist()[1:]
print(f"Available Themes: {stop_temas}")

# User Interaction
stop_tema = input('Choose a theme: ')
stop_letra = input("Choose a letter: ").upper()

# Row mapping (A=0, B=1, etc.) using ASCII values
stop_numero = ord(stop_letra) - 65

# Retrieving the answer from Graphic.xlsx
try:
    stop_celula = Excel.loc[stop_numero, stop_tema]
    print(f"\nResult for {stop_tema} starting with {stop_letra}: {stop_celula}")
except Exception:
    print("Selection error: Check if the theme and letter are valid.")


Database Configuration (Graphic.xlsx)
The spreadsheet must be formatted with the following headers:
Stop!: Column with letters from A to Z.
Categories: Columns such as Animals, Names, Drinks, Color, Movie, Country.
Specific English entries for difficult letters:
W: Wales (Country)
X: Xian (City/Region)
Y: Yemen (Country)
Technical Requirements
The project requires the [pandas](https://pandas.pydata.org/) and openpyxl libraries. Install them via terminal:
bash
pip install pandas openpyxl

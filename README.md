# BookCatalogScraper

A Robotic Process Automation (RPA) project developed with **UiPath Studio**. The robot extracts book information from the Books to Scrape website and exports the results into a CSV file.

## 1. Project Overview

BookCatalogScraper automates the process of collecting book information from an online catalog.

The user enters the number of catalog pages to process. The robot navigates through the catalog, extracts the available book information, and saves the results to a CSV file.

**Website:** https://books.toscrape.com/

## 2. Features

- User-defined number of pages to scrape.
- Input validation.
- Browser automation using UiPath.
- Screen scraping using the Get Text activity.
- Data scraping using Extract Table Data.
- Extraction of book titles, prices, and availability.
- Export of extracted information to CSV.
- Completion message showing the extraction result.

## 3. Technologies

- UiPath Studio
- Visual Basic (VB.NET expressions)
- UI Automation
- DataTable
- CSV

## 4. Workflow

1. Display a welcome message.
2. Ask the user how many pages to process.
3. Validate the entered number.
4. Open the Books to Scrape website.
5. Extract book titles, prices, and availability.
6. Save the extracted information to a CSV file.
7. Display a completion message.

## 5. Project Structure

```text
BookCatalogScraper/
├── Main.xaml
├── project.json
├── README.md
├── Documentation/
│   ├── Project_Report.md
│   └── Screenshots/
└── Output/
    └── books_output.csv
```

## 6. How to Run

1. Clone or download this repository.
2. Open UiPath Studio.
3. Open the project using `project.json`.
4. Restore any required dependencies.
5. Open and run `Main.xaml`.
6. Enter the desired number of catalog pages.
7. Check the generated CSV output.

## 7. Output

The robot exports the extracted information into `books_output.csv`.

The output includes:
- Book title
- Price
- Availability

## 8. Learning Objectives

This project demonstrates practical RPA concepts, including:

- Variables and data types.
- Input dialogs and validation.
- Browser automation.
- Screen scraping and data scraping.
- DataTable handling.
- CSV file generation.

## 9. Disclaimer

This project uses Books to Scrape, a demonstration website intended for practicing web scraping. It is an educational project and is not intended for commercial data collection.

## 10. Author

Developed as a university RPA course project.

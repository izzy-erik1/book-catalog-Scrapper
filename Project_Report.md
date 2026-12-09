# BookCatalogScraper — Project Report

## 1. Introduction

The purpose of this project is to develop a Robotic Process Automation solution using UiPath Studio to automate the extraction of book information from an online catalog.

## 2. Problem Description

Manually collecting book titles, prices, and availability from multiple catalog pages is repetitive and time-consuming.

The developed robot automates this process based on the number of pages specified by the user.

## 3. Implementation

### User Interaction
- Input Dialog collects the desired page count.
- Input validation checks that the entered value is a positive integer.

### Browser Automation
- Use Application/Browser opens the catalog website.
- Get Text retrieves the page heading.

### Data Extraction
- Extract Table Data identifies repeated book entries.
- The robot collects book titles, prices, and availability.
- Pagination is controlled using the user's requested page count.

### Data Export
- Write CSV exports the extracted DataTable.
- The output is stored in `books_output.csv`.

## 4. Testing

| Test | Expected result |
|---|---|
| Enter 1 page | Extract one page |
| Enter 3 pages | Extract three pages |
| Enter 0 | Reject invalid input |
| Enter text | Reject invalid input |
| Complete extraction | Generate CSV file |

## 5. Screenshots

Add screenshots showing:
1. Main.xaml workflow.
2. Input Dialog.
3. Books to Scrape website.
4. Extract Table Data configuration.
5. Successful extraction.
6. Generated CSV file.

## 6. Conclusion

The project demonstrates how UiPath can automate browser interaction, extract structured information, validate user input, and generate CSV reports.

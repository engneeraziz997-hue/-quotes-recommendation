# BrainyQuote Scraper

<p align="center">
  <strong>A Hierarchical Web Scraping System for Extracting, Organizing, and Storing Quotations from BrainyQuote</strong>
</p>

<p align="center">
  <a href="https://www.python.org/">
    <img src="https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.8+">
  </a>
  <a href="https://www.selenium.dev/">
    <img src="https://img.shields.io/badge/Selenium-Web_Automation-43B02A?style=for-the-badge&logo=selenium&logoColor=white" alt="Selenium">
  </a>
  <a href="https://www.crummy.com/software/BeautifulSoup/">
    <img src="https://img.shields.io/badge/BeautifulSoup4-HTML_Parsing-964B00?style=for-the-badge" alt="BeautifulSoup4">
  </a>
  <a href="https://www.sqlite.org/">
    <img src="https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
  </a>
  <a href="https://opensource.org/licenses/MIT">
    <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License">
  </a>
</p>

---

## Table of Contents

- [Overview](#overview)
- [Project Objectives](#project-objectives)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Scraping Workflow](#scraping-workflow)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Database Architecture](#database-architecture)
- [Installation and Setup](#installation-and-setup)
- [Usage Guide](#usage-guide)
- [Database Query Examples](#database-query-examples)
- [Error Handling and Recovery](#error-handling-and-recovery)
- [Requirements and Compatibility](#requirements-and-compatibility)
- [Security and Responsible Scraping](#security-and-responsible-scraping)
- [Performance and Scalability](#performance-and-scalability)
- [Development Roadmap](#development-roadmap)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)
- [Developer](#developer)

---

## Overview

**BrainyQuote Scraper** is a Python-based web scraping system designed to extract, organize, and persist quotations from [BrainyQuote](https://www.brainyquote.com/) in a structured SQLite database.

The project implements a hierarchical extraction strategy that follows the website's content organization rather than relying on isolated page-level scraping.

The extraction process begins with alphabetical topic indexes, progresses through main topics and their associated subtopics, and continues through paginated topic pages to collect individual quotations and author information.

The collected data is stored in a relational SQLite database containing dedicated tables for quotations, topic hierarchies, alphabetical indexing, extraction metadata, statistics, and error tracking.

This architecture provides an organized foundation for:

- Structured quotation collection.
- Topic-based data organization.
- Relational database querying.
- Data analysis and exploration.
- Future data engineering and processing workflows.

The project separates browser automation, HTML parsing, extraction operations, and database initialization into dedicated Python modules to improve code organization and maintainability.

## Project Objectives

The primary objectives are:

1. **Hierarchical Data Extraction:** Implement a structured process for navigating alphabetical indexes, topics, subtopics, and individual quotation pages.
2. **Automated Browser Interaction:** Use Selenium-based browser automation to interact with website content.
3. **Structured Data Storage:** Persist extracted information in an SQLite relational database.
4. **Data Integrity:** Reduce duplicate records and preserve previously collected information.
5. **Execution Recovery:** Maintain error and progress information to support interrupted extraction workflows.
6. **Modular Architecture:** Separate scraping responsibilities into independent Python scripts.

---

## Key Features

### 1. Hierarchical Web Scraping

The scraper follows the website's content hierarchy to discover and extract quotation data.

Capabilities include:

- Discovering topics through alphabetical indexes.
- Extracting main topics.
- Identifying associated subtopics.
- Navigating paginated topic results.
- Collecting quotation text.
- Extracting associated author information.
- Organizing quotations according to their topics.

**Technical value:** This approach provides a structured extraction pipeline that reflects the relationships between the website's content categories.

### 2. Browser Automation

The project uses browser automation to navigate and interact with website pages.

Implemented technologies and capabilities include:

- Selenium for browser automation.
- Undetected ChromeDriver integration.
- Automated page navigation.
- Interaction with dynamically rendered content.
- Browser utility separation through a dedicated module.

**Technical value:** Browser automation enables interaction with pages that may require JavaScript rendering or browser-based navigation.

### 3. HTML Parsing and Data Extraction

BeautifulSoup4 is used to parse HTML documents and extract relevant information.

The extraction process covers:

- Quotation content.
- Author names.
- Topic information.
- Page-related metadata.

**Technical value:** Separating HTML parsing from browser navigation helps organize the extraction logic.

### 4. Structured Database Persistence

Extracted information is stored in an SQLite database.

The database includes dedicated tables for:

- Quotations.
- Topics.
- Indexed topics.
- Alphabetical indexing metadata.
- Extraction statistics.
- Error tracking.

**Technical value:** Persistent relational storage makes the collected information available for subsequent SQL queries and data analysis.

### 5. Data Integrity and Deduplication

The project incorporates data management mechanisms intended to reduce unnecessary duplication.

These include:

- Duplicate prevention during collection.
- Preservation of previously collected information.
- Separation of quotation and indexing records.
- Support for incremental collection workflows.

### 6. Error Tracking and Recovery

The project includes mechanisms for recording extraction failures and maintaining retry-related information.

The intended capabilities include:

- Recording scraping errors.
- Maintaining retry-related information.
- Preserving previously collected data.
- Supporting recovery after interrupted operations.
- Reducing unnecessary repetition of completed work.

---

## System Architecture

The project follows a modular, hierarchical scraping architecture.

Each Python script is responsible for a specific stage of the extraction pipeline.

### High-Level Architecture

```mermaid
flowchart TD
    A["BrainyQuote Website"] --> B["Alphabetical Index Discovery"]
    B --> C["Main Topic Extraction"]
    C --> D["Subtopic Discovery"]
    D --> E["Paginated Topic Pages"]
    E --> F["Quote and Author Extraction"]
    F --> G["Data Processing"]
    G --> H[("SQLite Database")]

    H --> I["Quotation Records"]
    H --> J["Topic and Index Metadata"]
    H --> K["Statistics and Error Records"]

    I --> L["SQL Queries and Data Analysis"]
    J --> L
```

### Architectural Components

| Component | Responsibility |
|---|---|
| Browser Utilities | Initialize and manage browser automation. |
| Indexed Topic Scraper | Discover alphabetically indexed topics. |
| Topic Scraper | Extract main topics and their associated subtopics. |
| Page Scraper | Navigate topic pages and collect quotations. |
| HTML Parsing | Extract structured information from page content. |
| Database Initialization | Create the required SQLite database tables. |
| Error Management | Record failed operations and retry-related information. |

### Component Interaction

The extraction components operate in a sequential workflow:

1. Browser utilities provide the browser automation environment.
2. The indexed topic scraper discovers topics associated with alphabetical indexes.
3. The topic scraper processes the discovered topic hierarchy.
4. The page scraper navigates through topic pages.
5. Extracted quotation information is processed and stored in SQLite.
6. Error-related information is maintained for troubleshooting and recovery.

---

## Scraping Workflow

The project divides the extraction process into six logical stages.

| Stage | Operation | Description |
|---|---|---|
| 1 | Alphabetical Discovery | Identify topics associated with alphabetical indexes. |
| 2 | Topic Extraction | Collect main topics and associated subtopics. |
| 3 | Pagination Processing | Navigate available topic pages. |
| 4 | Quote Extraction | Extract quotation text, author names, and associated topics. |
| 5 | Data Persistence | Store extracted records in SQLite. |
| 6 | Error Tracking | Record failures and maintain recovery-related information. |

### Workflow Diagram

```mermaid
flowchart TD
    A["Start"] --> B["Initialize Database"]
    B --> C["Initialize Browser"]
    C --> D["Discover Indexed Topics"]
    D --> E["Extract Main Topics"]
    E --> F["Extract Subtopics"]
    F --> G["Process Topic Pagination"]
    G --> H["Extract Quotations and Authors"]
    H --> I["Process Extracted Data"]
    I --> J["Store Records in SQLite"]
    J --> K["Record Errors and Progress Information"]
    K --> L["Continue or Finish"]
```

The stages are implemented through separate scripts, allowing individual extraction components to be maintained and executed independently.

---

## Technology Stack

The following technologies form the documented project stack.

| Category | Technology | Purpose |
|---|---|---|
| Programming Language | Python 3.8+ | Core application logic and scraping orchestration. |
| Browser Automation | Selenium | Automated website navigation and interaction. |
| Browser Driver | Undetected ChromeDriver | Browser automation integration. |
| HTML Parsing | BeautifulSoup4 | Parsing HTML documents and extracting information. |
| Database | SQLite | Persistent storage of quotations and metadata. |
| Query Language | SQL | Retrieving and managing stored records. |
| Browser | Google Chrome | Browser environment for automated extraction. |

### Official Documentation

- [Python Documentation](https://docs.python.org/3/)
- [Selenium Documentation](https://www.selenium.dev/documentation/)
- [BeautifulSoup Documentation](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- [SQLite Documentation](https://www.sqlite.org/docs.html)

---

## Project Structure

The documented repository structure is:

```text
brainyquote-scraper/
│
├── create_tables.py
│   └── Initializes the SQLite database and creates tables.
│
├── new_browser_utils.py
│   └── Browser initialization and automation utilities.
│
├── new_scrape_indexed_topics.py
│   └── Extracts alphabetically indexed topics.
│
├── new_scrape_topics.py
│   └── Collects main topics and their subtopics.
│
├── new_scrape_pages.py
│   └── Navigates topic pages and extracts quotations.
│
├── requirements.txt
│   └── Python project dependencies.
│
├── .gitignore
│   └── Excludes unnecessary files from version control.
│
├── LICENSE
│   └── MIT License.
│
└── README.md
    └── Project documentation.
```

### Main Script Responsibilities

| File | Responsibility |
|---|---|
| `create_tables.py` | Initializes the SQLite database schema. |
| `new_browser_utils.py` | Provides browser initialization and automation utilities. |
| `new_scrape_indexed_topics.py` | Extracts alphabetically indexed topics. |
| `new_scrape_topics.py` | Extracts main topics and subtopics. |
| `new_scrape_pages.py` | Navigates topic pages and extracts quotations. |
| `requirements.txt` | Defines Python dependencies. |

---

## Database Architecture

The project uses **SQLite** as its persistent relational database.

The database is designed to organize quotation records, topic hierarchies, alphabetical indexes, extraction metadata, statistics, and error information.

### Database Schema Overview

| Table | Description |
|---|---|
| `quotes` | Stores quotation text, author names, and associated topics. |
| `topics` | Stores topic information and pagination metadata. |
| `indexed_topics` | Maintains relationships between main topics and subtopics. |
| `indexed_topics_info` | Stores topic-related statistics and metadata. |
| `lett_of_ind_tops` | Maps alphabetical letters to indexed main topics. |
| `letter_info` | Stores metadata and statistics associated with alphabetical letters. |
| `errors` | Records scraping errors and retry-related information. |

### Database Design Objectives

The database organization supports:

- Structured quotation storage.
- Separation of quotation records and topic indexing information.
- Relationships between alphabetical indexes and topic hierarchies.
- Extraction progress and error tracking.
- SQL-based data retrieval.
- Preservation of previously collected records.

**Schema note:** Exact column definitions, primary keys, foreign keys, indexes, and constraints should be verified against `create_tables.py`. They are not specified here.

---

## Installation and Setup

### Prerequisites

Before installing the project, ensure that the following requirements are available.

| Requirement | Specification |
|---|---|
| Python | 3.8 or later |
| Browser | Google Chrome |
| Browser Automation | Selenium |
| Browser Driver | Compatible ChromeDriver environment |
| HTML Parsing | BeautifulSoup4 |
| Database | SQLite |
| Internet | Required |
| Dependencies | `requirements.txt` |

### 1. Clone the Repository

```bash
git clone https://github.com/engneeraziz997-hue/brainyquote-scraper.git

cd brainyquote-scraper
```

### 2. Create a Virtual Environment

Creating a virtual environment helps isolate project dependencies.

**Windows:**

```bash
python -m venv .venv

.venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv .venv

source .venv/bin/activate
```

### 3. Upgrade pip

```bash
python -m pip install --upgrade pip
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Verify Browser Availability

Ensure that Google Chrome is installed and that the browser-driver configuration is compatible with the installed Selenium environment.

The project also integrates Undetected ChromeDriver.

### 6. Initialize the Database

Run:

```bash
python create_tables.py
```

This script initializes the SQLite database and creates the required tables according to the implemented database schema.

---

## Usage Guide

The scraping workflow is executed through dedicated Python scripts.

Run the stages in the following order.

### Step 1: Configure the Starting Letter

Open:

```text
new_scrape_indexed_topics.py
```

Locate the letter configuration and specify the alphabetical letter from which the extraction process should begin.

The exact configuration variable depends on the implementation of the script.

### Step 2: Extract Indexed Topics

Execute:

```bash
python new_scrape_indexed_topics.py
```

This stage discovers and collects indexed topics associated with the selected alphabetical letter.

### Step 3: Extract Main Topics and Subtopics

Execute:

```bash
python new_scrape_topics.py
```

This stage processes the discovered topic structure and collects associated topic information.

### Step 4: Extract Quotations

Execute:

```bash
python new_scrape_pages.py
```

This stage navigates through topic pages and extracts quotation records and their associated authors.

### Recommended Execution Order

```text
1. Initialize Database
        |
        v
2. Configure Starting Letter
        |
        v
3. Extract Indexed Topics
        |
        v
4. Extract Main Topics and Subtopics
        |
        v
5. Extract Quotations
        |
        v
6. Query the SQLite Database
```

### Execution Notes

- Initialize the database before starting the extraction process.
- Maintain a stable internet connection.
- Ensure Chrome and the browser driver are configured correctly.
- Review error records when extraction encounters failures.
- Avoid running multiple scraping instances against the same database unless concurrent access has been tested.
- Follow the documented execution sequence to maintain the intended data dependencies.

---

## Database Query Examples

After collecting quotation records, the SQLite database can be queried using standard SQL operations.

The following examples assume that the database is named `quotes.db` and that the `quotes` table contains the columns `topic`, `author`, and `quote`, as used in the supplied examples.

### Example 1: Retrieve the First 10 Quotations

```python
import sqlite3

DATABASE_PATH = "quotes.db"

conn = sqlite3.connect(DATABASE_PATH)
cursor = conn.cursor()

cursor.execute("""
    SELECT topic, author, quote
    FROM quotes
    LIMIT 10
""")

for topic, author, quote in cursor.fetchall():
    print(f"Topic: {topic}")
    print(f"Author: {author}")
    print(f"Quote: {quote}")
    print("-" * 50)

conn.close()
```

### Example 2: Retrieve Quotations by Author

```python
import sqlite3

conn = sqlite3.connect("quotes.db")
cursor = conn.cursor()

cursor.execute("""
    SELECT topic, author, quote
    FROM quotes
    WHERE author = ?
""", ("Albert Einstein",))

for row in cursor.fetchall():
    print(row)

conn.close()
```

### Example 3: Count Stored Quotations

```python
import sqlite3

conn = sqlite3.connect("quotes.db")
cursor = conn.cursor()

cursor.execute("""
    SELECT COUNT(*)
    FROM quotes
""")

total_quotes = cursor.fetchone()[0]

print(f"Total quotations: {total_quotes}")

conn.close()
```

**Note:** The database filename and column definitions should be checked against the actual database initialization script before using these examples.

---

## Error Handling and Recovery

Web scraping operations can encounter unexpected website changes, network interruptions, browser failures, and incomplete page loads

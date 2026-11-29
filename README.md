# Layoffs Data Cleaning Using SQL (MySQL)

## 📌 Project Overview

This project focuses on cleaning and preparing a real-world layoffs dataset using **MySQL**. The objective is to identify and handle data quality issues such as duplicate records, inconsistent values, missing information, and incorrect data formats.

The project demonstrates practical SQL skills used by Data Analysts to transform raw data into a clean and reliable dataset for further analysis.

## 🎯 Project Objectives

- Identify and remove duplicate records.
- Standardize inconsistent company, industry, and country values.
- Convert date columns into proper DATE format.
- Identify and handle NULL and blank values.
- Populate missing industry information wherever matching records are available.
- Remove unnecessary columns after cleaning.

## 🛠️ Tools & Technologies

- **Database:** MySQL
- **Language:** SQL
- **SQL Concepts:** CTEs, Window Functions, Self Joins, UPDATE, DELETE, ALTER TABLE, CASE-related data handling, String Functions.

## 📂 Dataset

The project uses a company layoffs dataset containing information about:

- Company
- Location
- Industry
- Total employees laid off
- Percentage of employees laid off
- Date
- Company funding stage
- Country
- Funds raised (millions)

## 🔍 Data Cleaning Process

### 1. Creating a Staging Table

Created staging tables to preserve the original dataset and perform cleaning operations separately.

```sql
CREATE TABLE layoffs_staging
LIKE layoffs;

INSERT INTO layoffs_staging
SELECT *
FROM layoffs;
```

### 2. Removing Duplicate Records

Used `ROW_NUMBER()` and a Common Table Expression (CTE) to identify duplicate records based on multiple columns.

```sql
WITH duplicate_cte AS (
    SELECT *,
    ROW_NUMBER() OVER (
        PARTITION BY company, location, industry,
        total_laid_off, percentage_laid_off,
        date, stage, country, funds_raised_millions
    ) AS row_num
    FROM layoffs_staging
)
SELECT *
FROM duplicate_cte
WHERE row_num > 1;
```

Created a second staging table and removed records where `row_num > 1`.

### 3. Standardizing Data

Performed several transformations to make the data consistent.

**Company names:**

```sql
UPDATE layoffs_staging2
SET company = TRIM(company);
```

**Industry names:**

Standardized industry values beginning with `Crypto` into a consistent category.

```sql
UPDATE layoffs_staging2
SET industry = 'Crypto'
WHERE industry LIKE 'Crypto%';
```

**Country names:**

Removed trailing periods from United States entries.

```sql
UPDATE layoffs_staging2
SET country = TRIM(TRAILING '.' FROM country)
WHERE country LIKE 'United States%';
```

### 4. Standardizing Date Formats

Converted the date column from text format into MySQL DATE format.

```sql
UPDATE layoffs_staging2
SET date = STR_TO_DATE(date, '%m/%d/%Y');

ALTER TABLE layoffs_staging2
MODIFY COLUMN date DATE;
```

### 5. Handling NULL and Blank Values

Converted empty industry values into NULL.

```sql
UPDATE layoffs_staging2
SET industry = NULL
WHERE industry = '';
```

Used a self-join to populate missing industry information using matching company records.

```sql
UPDATE layoffs_staging2 t1
JOIN layoffs_staging2 t2
    ON t1.company = t2.company
SET t1.industry = t2.industry
WHERE t1.industry IS NULL
AND t2.industry IS NOT NULL;
```

### 6. Removing Unnecessary Records

Removed records where both total layoffs and percentage laid off were missing.

```sql
DELETE
FROM layoffs_staging2
WHERE total_laid_off IS NULL
AND percentage_laid_off IS NULL;
```

### 7. Removing Unnecessary Columns

Dropped the temporary `row_num` column after completing duplicate removal.

```sql
ALTER TABLE layoffs_staging2
DROP COLUMN row_num;
```

## 📚 SQL Concepts Practiced

| SQL Concept | Application |
|---|---|
| CREATE TABLE | Creating staging tables |
| INSERT INTO | Copying raw data |
| ROW_NUMBER() | Identifying duplicates |
| CTE | Organizing duplicate detection |
| TRIM() | Cleaning company names |
| LIKE | Standardizing industry values |
| STR_TO_DATE() | Converting date formats |
| UPDATE | Modifying inconsistent data |
| Self JOIN | Filling missing industry values |
| DELETE | Removing unwanted records |
| ALTER TABLE | Modifying table structure |
| NULL handling | Managing missing information |

## 📈 Project Outcome

The project demonstrates how raw layoffs data can be transformed into a cleaner dataset using SQL.

Key outcomes:

- Duplicate records identified and removed.
- Inconsistent text values standardized.
- Date values converted into proper DATE format.
- Missing industry values populated where matching information was available.
- Records with both layoffs measures missing removed.
- Temporary columns removed after cleaning.

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Working with real-world datasets.
- Identifying data quality issues.
- Writing SQL queries for data cleaning.
- Using CTEs and window functions.
- Performing self-joins to handle missing information.
- Preparing datasets for business analysis.

## 🚀 Future Improvements

- Perform detailed exploratory data analysis (EDA).
- Analyze layoffs by industry, company, and country.
- Identify companies with the highest layoffs.
- Analyze layoffs trends over time.
- Create an interactive dashboard using Power BI.

---

**Project Type:** Data Analytics | SQL Data Cleaning

**Database:** MySQL

**Author:** Rupam Ghosh

# 🌍 World Database Analysis Using MySQL Workbench

[![SQL](https://img.shields.io/badge/SQL-Query%20Analysis-4479A1?logo=postgresql&logoColor=white)]()
[![Database](https://img.shields.io/badge/Database-MySQL-00618A?logo=mysql&logoColor=white)]()
[![Project Status](https://img.shields.io/badge/Status-Completed-success)]()

## 📝 Project Summary

The following table lists the advanced SQL queries used to analyze the **Country**, **City**, and **CountryLanguage** tables in the **World** database, covering **aggregate functions**, **calculated fields**, **sorting**, **filtering**, and **joining operations**. This project was completed during a **Data Technician Bootcamp** and irrors the analytical tasks expected of a **Junior Data Analyst**.

# 📘 Summary Table

| # | Task Title | Scenario Summary | Query Type | SQL Query |
|---|------------|------------------|------------|-----------|
| 1 | Count Cities in USA | Count cities in the United States. | Filtering | `SELECT DISTINCT name FROM city WHERE countrycode="USA";` |
| 2 | Highest Life Expectancy | Identify country with highest life expectancy. | Sorting | `SELECT Code, Name, LifeExpectancy FROM Country ORDER BY LifeExpectancy DESC;` |
| 3 | Cities with “New” | Find cities containing the word "New". | Pattern Matching | `SELECT * FROM City WHERE name LIKE '%new%';` |
| 4 | Top 10 Populated Cities | Retrieve first 10 most populated cities. | Sorting + Limit | `SELECT * FROM City ORDER BY population DESC LIMIT 10;` |
| 5 | Population > 2M | Find large metropolitan areas. | Filtering | `SELECT * FROM City WHERE population > 2000000;` |
| 6 | Cities Starting with “Be” | List cities starting with prefix “Be”. | Pattern Matching | `SELECT * FROM City WHERE name LIKE 'BE%';` |
| 7 | Population 500k–1M | Identify mid-sized cities. | Range Filter | `SELECT * FROM City WHERE population BETWEEN 500000 AND 1000000 ORDER BY name;` |
| 8 | Sort Cities Alphabetically | Alphabetically list all cities. | Sorting | `SELECT * FROM City ORDER BY name;` |
| 9 | Population Density | Calculate density using population/surface area. | Join + Calculated Field | `SELECT *, (c.population/surfaceArea) AS density FROM city c JOIN country co ON c.countrycode=co.code;` |
| 10 | City Name Frequency | Count occurrences of repeated city names. | Grouping | `SELECT name, COUNT(*) FROM city GROUP BY name ORDER BY name;` |
| 11 | Lowest Population | Identify cities with the smallest populations. | Sorting + Limit | `SELECT * FROM City ORDER BY population LIMIT 15;` |
| 12 | Largest Countries | Rank countries by population. | Sorting | `SELECT code, name, population FROM country ORDER BY population DESC LIMIT 20;` |
| 13 | Capital of Spain | Fetch Madrid with country metadata. | Multi-Table Join | `SELECT c.name, co.name FROM city c JOIN country co ON c.countrycode=co.code WHERE co.name='Spain' AND c.name='Madrid';` |
| 14 | Cities in Europe | List all European cities. | Join + Filtering | `SELECT DISTINCT c.name FROM city c JOIN country co ON c.countrycode=co.code WHERE continent='Europe' ORDER BY name;` |
| 15 | Avg Population per Country | Calculate average population. | Aggregation | `SELECT co.name, AVG(co.population) FROM city c JOIN country co ON c.countrycode=co.code GROUP BY co.name;` |
| 16 | Capital City Population Ranking | Compare largest cities per country. | Subquery | `SELECT co.name, c.name, c.population FROM city c JOIN country co ON c.countrycode=co.code WHERE (c.countrycode, c.population) IN (SELECT countrycode, MAX(population) FROM city GROUP BY countrycode);` |
| 17 | Low Population Density | Identify sparsely populated countries. | Calculated Field | `SELECT co.name, co.population/SurfaceArea AS density FROM country co ORDER BY density;` |
| 18 | High GDP per Capita | Find cities exceeding average GDP per capita. | Calculation + Filtering | `SELECT c.name, (co.GNP*1e6)/co.population AS gdp FROM city c JOIN country co ON c.countrycode=co.code WHERE (co.GNP*1e6)/co.population >= 8474.65 ORDER BY gdp DESC;` |
| 19 | Rows 31–40 by Population | Retrieve cities ranked 31–40 by population. | Pagination | `SELECT name, population FROM city ORDER BY population DESC LIMIT 30,10;` |

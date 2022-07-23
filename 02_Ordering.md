### Sorting
```
SELECT * FROM Customers
ORDER BY Country;
```
### Sort with multiple columns
```
SELECT * FROM Customers
ORDER BY Country, CustomerName;
```
### Different sortings for every column
```
SELECT * FROM Customers
ORDER BY Country ASC, CustomerName DESC;
```
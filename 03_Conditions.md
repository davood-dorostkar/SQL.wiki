## Simple condition
```
SELECT * FROM mytable 
WHERE UserName='davood'
```
## Multiple conditions
```
SELECT * FROM mytable 
WHERE UserName='davood' AND DateTime = '1401-03-03'
```
## Between
```
SELECT * FROM mytable 
WHERE UserName='fallah2' and DateTime between '1401-03-02 00:00:00' and '1401-03-03 00:00:00'
```
## Exclude results
>simple:
```
select * from mytable 
where UserName <> 'davood'
```
>more sophisticated
```
select * from mytable 
where DateTime > '1401-02-26 00:00:00'
and not (UserName='david' and DateTime between '1401-03-02 00:00:00' and '1401-03-03 00:00:00')
and not (UserName='davood')
```
### Null values
```
SELECT * FROM tableName WHERE item IS NULL;
```
```
SELECT * FROM tableName WHERE item IS NOT NULL;
```
you can select a column based on non-selected columns:
```
SELECT firstName FROM tableName WHERE lastName IS NULL;
```
Revised Entity Classes and Relationships V2 
To be edited
1.	Employment Type/Classification – 7 different types of employment mentioned
Employment Position – Accountant or Manager or Professor etc
2.	HOLDS – Cardinality of many - to-many  -  Many positions can be held by different people.
3.	Determined by – many – to- 1 – For eg. Manager position, based on joining date, the salary might differ.
4.	More to discuss with team.
5.	Harvard is the only employer- Do we need the entity? – No we do not need this.. can be replaced by Department. – HIRES (relationship which might be affected) – or take dept as attribute of employer
6.	Instead of working hours per week- Max allowed working hours makes sense in combination with title and position.
7.	 Instead of 2 different relationship pays and earns- combine employee, employer and salary into one relationship “PAYS” and have an arity 3.  - 1-to-many - 1 department pays many employees and many different salaries
8.	Department hires Employee 
9.	Cardinality – many to many – “HAS”. “ISSUED BY”- is not necessary
10.	“EMPLOYS”- not necessary 
11.	Don’t have to worry coz employs is being deleted
12.	Since we are looking for a qualified candidate/s – it can be 1 -to – 1
13.	Change domain to employee . Each employee is associated with an unique contract – 1-to-1 or An employee has multiple contracts – 1-to-many
14.	Many- to – many
15.	Many – to – many
16.	Many – to - many

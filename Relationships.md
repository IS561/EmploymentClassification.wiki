# Relationship
## 1.HOLDS
- Scope Note: Participation of an employee in an employment position
- Domain: Employee
- Codomain: Employment Position
- Arity:2
- Cardinality: 1-to-many 

## 2.DETERMINED BY
- Scope Note: Salary differs based on the employment position
- Domain: Salary		
- Codomain: Employment Position
- Arity: 2
- Cardinality:  1- to -1

## 3.PAYS
- Scope Note: Employer pays a certain amount of salary for someone who works for him.
- Domain:  Employer
- Codomain: Salary
- Arity: 2
- Cardinality:  many-to-many
- Remarks: Harvard University pays 20$ per hours for students who work for them.

## 4.EARNS
- Scope Note: Employee earns a certain amount of salary based on her/his working.
- Domain: Employee
- Codomain: Salary
- Arity: 2
- Cardinality:  many-to-1 
- Remarks: For example, Sam earns 50$ per hour as a regular employee.

## 5.EQUAL OR GREATER AMOUNT
- Scope Note: different amounts of salary have an asymmetric relationship
- Domain: Salary
- Codomain: Salary
- Arity: 2
- Cardinality:  many-to-many 
- Remarks: For example, 50$ per hour for regular employment is an equal or greater amount than 20$ per hour for student 
  employment.

## 6.HIRES
- Scope Note: Employee is recruited by an employer. 
- Domain: Employer
- Codomain: Employee
- Arity: 2
- Cardinality: many to many

## 7.WORKS FOR
- Scope Note: The department is the beneficiary of tasks performed by the employee. 
- Domain: Employee
- Codomain: Department
- Arity: 2
- Cardinality:  many to many

## 8.HAS
- Scope Note: Department has multiple employment positions
- Domain: Department
- Codomain: Employment Position
- Arity: 2
- Cardinality:  1 to many

## 9.ISSUED BY
- Scope Note: Salary is issued by the department
- Domain: Salary
- Codomain: Department
- Arity: 2
- Cardinality:  1 to 1

## 10.EMPLOYS
- Scope Note: A Department employs an employee for the Employer, which is Harvard University.
- Domain: Department
- Codomain: Employer 
- Arity: 2
- Cardinality:  1 to 1

## 11.SEEKS
- Scope Note: A Department seeks a qualified candidate to become an employee.
- Domain: Department
- Codomain: Employee 
- Arity: 2
- Cardinality:  1 to many

## 12.IS AGREED ON
- Scope Note: Contract states the amount of salary agreed upon. 
- Domain: Salary
- Codomain: Contract 
- Arity: 2
- Cardinality:  1 to 1

## 13.INCLUDES
- Scope Note: Employment position is stated in the contract.
- Domain: Contract
- Codomain: Employment Position
- Arity: 2
- Cardinality:  1-to-1

## 13.REGULATE
- Scope Note: Policy regulate and limit the working status of an employee
- Domain: Policy
- Codomain: employee
- Arity: 2
- Cardinality: 1-to-many

## 14.GUIDE
- Scope Note: Policy is to provide guidance for contract
- Domain: Policy
- Codomain: Contract
- Arity: 2
- Cardinality: 1-to-1  

 



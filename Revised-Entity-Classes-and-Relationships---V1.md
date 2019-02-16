Relevant Entity Classes

	• Employment Type 
		○ Description: A classification of employment one falls under, based on HR policy, like regular, temporary, intern, etc.
		○ Attributes:
			§ TypeID
			
	• Employment Position
		○ Description:  A specific job post with competency requirements, like an accountant post, professor post, admissions counselor post, etc.
		○ Attributes:
			§ PositionID
			§ PositionName
			§ PositionDuration
			§ WeeklyHours
			§ Position Department?

	• Appointment
		○ Description:  The act of an employee holding a specific position.  This is different than employment position as an instance of position will continue to exist as long as the department offers it. An instance of appointment exists only as long as an employee occupies a position.
		○ Attributes:
			§ EmployeeName
			§ PositionName
			§ Salary
			§ TimeLength
			§ TimeUnit (hours,months, years)
	
	• Time Employed
		○ Description:  Amount of time an employee has been employed by the university in the prior fiscal year.  For example, John has been employed by the university in 9 months out of the prior fiscal year.
		○ Attributes
			§ TimeLength
			§ Unit (hours, months, years)
			
	• Salary
		○ Description:  An annual payment an employee receives as compensation for his/her employment.  
		○ Attributes
			§ Amount
			§ Unit (per hour, per week, per month, per year)
	
	• Employee
		○ Description:  An individual who works for the University and receive the requisite compensation for his/her position.
		○ Attributes
			§ Name
			§ Age
			
	• Department
		○ Description:  A division or area of responsibility under the university that employs multiple employees in various employment positions.
		○ Attributes
			§ Name
			
	• Student
		○ Description:  An individual who is taking classes and progressing towards a degree at the university.
		○ Attributes
			§ Name
			§ Age
			
	• Cooperative program
		○ Description:  An on job training program that must be fulfilled for successful completion of certain degrees.
		○ Attributes
			§ Program Name
		
	• Intern program
		○ Description:  An on job training program that must be fulfilled for successful completion of certain degrees.
			§ Program Name
		
Relevant Relationships

	• HAS
		○ Scope Note:  An employee has a type of employment at the university
		○ Domain: Employee
		○ Codomain: Employment Type 
		○ Arity: 2
		○ Cardinality: many-to-1
			§ Many employees can have one employment type
			§ One employee can also only have one employment type

	• HOLDS
		○ Scope Note:  Participation of an employee in an employment position
		○ Domain: Employee
		○ Codomain: Appointment
		○ Cardinality: 1-to-many
			§ An employee can receive multiple appointments to different positions
			§ An appointment to a specific position can only be made to one employee
			
	• FILLED BY
		○ Scope Note:  When an employment position has been assigned an appointment.
		○ Domain:  Employment Position
		○ Codomain:  Appointment
		○ Arity: 2
		○ Cardinality: 1-to-many
			§ A instance of position can have many appointments over time
			§ An instance of appointment can only be made to one position
			
	• IS REPLACING
		○ Scope Note:  Whether an employee is replacing a regular employee on temporary leave.
		○ Domain: Employee 
		○ Codomain: Employee
		○ Arity: 2
		○ Cardinality: 1-to-1
			§ One employee is temporarily replacing another employee
			
	• EMPLOYED FOR IN PRIOR FISCAL YEAR
		○ Scope Note:  Amount of time an employee is employed by the university in prior fiscal year
		○ Domain: Employee
		○ Codomain: Time Employed
		○ Arity: 2
		○ Cardinality:  many-to-1
			§ Many employees can be employed for the same amount of time
			§ One employee can only be employed for one amount of time 
	
	• IS ALSO
		○ Scope Note:  When an employee is also a student at the university
		○ Domain: Employee
		○ Codomain:  Student
		○ Arity: 2
		○ Cardinality: 1-to-1
			§ An employee can be a student
			§ A student can be an employee
			
	• IS A PART OF
		○ Scope Note:  Employee is a part of a program that would make him/her a co-op student.
		○ Domain: Employee
		○ Codomain:  Cooperative Program
		○ Arity: 2
		○ Cardinality: many-to-1
			§ Many employees can be part of a co-op program
			§ An employee can only belong to one co-op program
			
	• IS A PART OF
		○ Scope Note:  Employee is employed as part of an internship program.
		○ Domain:  Employee
		○ Codomain:  Intern Program
		○ Cardinality: many-to-1
			§ Many employees can be part of an intern program
			§ An employee can only belong to one intern program

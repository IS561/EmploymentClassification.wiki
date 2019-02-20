Copy from Sayantan's rationale. Please each of us add your thoughts like last time. 

In RDF we are considering the process where a university student also becomes a university employee. Here we are considering 5 entity classes – Policy, Department, Student, Co-Op and Internship program, Employment type.

When a student becomes a university employee, he must adhere to specific employee policy which belongs to entity class of Policy. A student as an instance comes under Student entity class.

When a student becomes an employee, it is related to instance Student Employment coming under entity class Employment type. 
A student employee is managed by a specific department which hires/manages him which itself comes under entity class Department.

A student when hired also becomes a part of internship/Co-op program and hence is related to the specific instance of internship program which is related to entity class Co-Op and Internship program. Here an inherent assumption has been made that any student employment is either an internship or Co-Op program.

Jiang's Rationale - Team effort

In this group assignment, we had four meetings totally. In the first online meeting, we decided the specific division of work and the deadline of each part of missions. During this meeting, we decided to divide into two groups and revise assignment 1 at the same time. And then we compared them and made a final version in the next online meeting. After divided into two groups, three of us organized an offline meeting to revise the first assignment according to the feedback the professor gave us. It was so efficient that it took us less than an hour to finish it. However, the second online meeting did not go well. We spent too much time comparing the two different modification schemes. End of the meeting we finalized the new set of entities and relationships. We decided to finish the remaining two charts by in-person meeting with six members. Despite the relative simplicity of UML diagrams and the fact that we spent more time working out what RDF diagrams were, this offline meeting was more efficient than expected. I strongly suggest that we conduct all future meetings offline because face-to-face communication will be more smooth and a lot of efficiencies can be improved.

Pujeethaa's Rationale - RDF 

In this diagram we illustrate the instance level representation of the scenario where given an employee’s detail, the HR tries to find to which of the 7 employment types the employee belongs to. We start of with taking the employee for instance – “employee A” and find out that employee A is also a student, is part of an intern program (the student can be from Harvard or any other university too). Since employee A is a student, from the student entity’s university attribute, it can be confirmed that the student is from Harvard university and hence this determines that the employee A’s employment type is “STUDENT EMPLOYMENT”. It is also understood that every employee has only one employment type associated with them. Since the employee A is managed by department X alone, the scenario of “CONCURRENT EMPLOYMENT”. Finally, employee A adheres to the policy imposed on him/her.

Saxue's Rationale -UML

A UML class diagram is made up of a set of classes and a set of relationships between classes.Before drawing the UML, we already rectified our entity classes and relationships. First, we draw nine rectangles to represent our entity classes, our scenario is determining which employment categories an employee at Harvard belongs to, so the employee should be in the center position so that we can make our diagram well-structured. Then we draw the solid lines to connect two classes which represent the relationship between them, the arrow points to the codomain, the number besides the rectangles represents the cardinality. After we finished the UML, we have more clear understanding about our system, we realized some problems about the relationship between Employee and Co-op & Intern Program, so we fixed it by adding a new relationship between Student and Co-op & Intern Program.

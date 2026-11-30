# Lab 2 - Conceptual Modeling using Draw.io
This lab will meet the following course objectives:
1. Determine appropriate entity structure for relational databases

2. Apply the correct terminology to an ER Model

3. Design an ER model

## Instructions
In this lab, you will practice writing business rules that describe the relationships between entities. Using the school ER diagram below, write and recreate a conceptual ER diagram that illustrates the relationships shown.

![alt text](https://instructorc.github.io/site/home/images/school_ERD.PNG)

You will record your relationships within this README file.  When writing down the relationships, follow the bullet points below.
- Entity names are uppercase and bolded
- The connecting verb is underlined
- Bidirectionality of the relationship is represented


Once you complete the README.md file, create an ER Diagram based on the relationships you identified. Create the ER Diagram using a free web-based tool called draw.io.  The shapes you will use to create your ER diagram can be found under the "Entity Relation" tab.  Instructions on how to use draw.io are in the assignment resources section below.

## Requirements

### Deliverable 1 (5 Points)
All relationships are identified, including the relationships that are formed when identifying the new **associative entities**

1) Student <int> Fills <int> Seat / Seat <int> Filled <int> Student
	- One to One Relationship, One Student will fill one Seat 
	
2) Student <int> Takes <int> Course / Students <int> can take many <int> course
 	- Many to Many Relationship, Many Students can take Many Course 


3) Course <int> Has <int> Selection / Courses <int> belong to Many <int> Selection
		- One to Many, Many Courses can belong to Selection 


4) Instructor <int> Teaches <int> Course 
	- One to Many Relationship, Instructor can teach many courses 

5) Professor <int> Teaches <int> Selection / Professor <int> owns many <int> Selection
	- One to Many Relationship, 
	
6) Student <int> Has <int> Enrollement / Student <int> can <int> Enrollment
	- One to Many Relationship 


### Deliverable 2 (5 Points)
Update the ReadMe.md file to reflect the relationships. The relationships adhere to the following bullet points below.
- Entity names are uppercase and bolded
- The connecting verb is <ins>underlined</ins>

- Bi-direction of the relationship is represented



### Deliverable 3 (5 Points)
A conceptual Entity Relationship Diagram(ERD) is created to reflect all entities and relationships identified in the write-up

Assumptions: 

Can a student take more than one course? Yes. The ERD shows students taking one or more courses.
Can a course have no students? No. Each course has one or more students.
Can a student exist without a seat? No. STUDENT and SEAT have a mandatory one-to-one relationship.
Can a seat exist without a student? No. The same one-to-one rule applies in reverse.
Can a course have more than one instructor? No. Each course is taught by exactly one instructor.
Can an instructor teach zero courses? No. Each instructor teaches one or more courses.
Can a section be taught by more than one professor? No. Each section has exactly one professor.
Can a professor teach zero sections? Yes. Professors teach zero or more sections.
Can a section belong to more than one course? No. (assumed; the ERD draws this line as many-to-many, so confirm it)
Can a student enroll in the same course twice? No. (assumed)
Can a student have more than one enrollment? Yes. Each student has one or more enrollments. (this follows from the ENROLLMENT associative entity)
Can a student have a seat in more than one seat assignment? No. (assumed; this follows from the one-to-one rule)
Can an instructor and a professor be the same person? No. (assumed; the ERD has separate entities for each)
Can a student's address change? Yes. (assumed; the address is a regular attribute, not part of the key)


## Submission Guidelines

For this lab, submit 2 items to the repository.  The two items that you will need to submit are listed below: 
1. The README.MD file that identifies the various Entities and briefly describes each entity, including possible attributes, relationships, and assumptions. 
   1. When identifying relationships, be sure to bold and uppercase the entity name, underline the verb, and make sure relationships are bidirectional. 
   2. When identifying assumptions, make sure to formulate assumptions based on what is represented in the school ERD with either a Yes or No. 
   3. You can override this README.md file that contains the instructions or extend this README.md file by listing your requirements below the lab Resources section.

2. The draw.io XML file that contains your ER Diagram.  You will also need to take a snippet of the ER Diagram and add it as an image in your README file.

Once you complete both items above, submit the link to your repository for lab 2 before the due date and time listed.  


## Lab Resources
- [Mark-down Syntax Cheat Sheet](https://enterprise.github.com/downloads/en/markdown-cheatsheet.pdf)
- [Make a ReadMe file Web-based Editor](https://www.makeareadme.com/)
- [Draw.io Web-based diagramming tool](https://app.diagrams.net/)
- [Creating Entity Relationship Diagrams using Draw.io](https://www.youtube.com/watch?v=lAtCySGDD48)

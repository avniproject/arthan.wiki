List of Metabase Reports - 

[1. Age-wise Registration](https://github.com/avniproject/arthan/wiki/Registration-based-Report-(Metabase)#age-wise-registration)

[2. Category wise Registration](https://github.com/avniproject/arthan/wiki/Registration-based-Report-(Metabase)#category-wise-registration)

[3. Class wise Registration](https://github.com/avniproject/arthan/wiki/Registration-based-Report-(Metabase)#class-wise-registration)

[4. Gender wise Registration](https://github.com/avniproject/arthan/wiki/Registration-based-Report-(Metabase)#gender-wise-registration)

[5. Streamwise Registration](https://github.com/avniproject/arthan/wiki/Registration-based-Report-(Metabase)#streamwise-registration)

[6. Line List of Children registered](https://github.com/avniproject/arthan/wiki/Registration-based-Report-(Metabase)#line-list-of-children-registered)

### Age-wise Registration

#### Logic: 
This is a bar graph. This shows the number of kids registered in the system by age. (<12,12,13,14,15,16,17,18,>18)

#### Metabse: 
[Bar Graph - Age wise Registration](https://reporting.avniproject.org/question/575)

#### X-Axis: 
On X-Axis, age is shown (<12,12,13,14,15,16,17,18,>18).

#### Y-Axis: 
On Y-Axis, it shows the count of kids registered in the system in that age group.

### Category wise Registration

#### Logic: 
This is a bar graph. This shows the number of kids registered in the system by caste category. (ST, SC, OBC, General)

#### Metabse: 
[Bar Graph - Category wise Registration](https://reporting.avniproject.org/question/577)

#### X-Axis: 
On X-Axis, caste category is shown (ST, SC, OBC, General)

#### Y-Axis: 
On Y-Axis, it shows the count of kids registered in the system in caste category.

### Class wise Registration

#### Logic: 
This is a bar graph. This shows the number of kids registered in the system by the class/std they are studying in. (6A, 7B etc)

#### Metabse: 
[Bar Graph - Class wise Registration](https://reporting.avniproject.org/question/580)

#### X-Axis:
On X-Axis, class/std are shown (6A, 7B, 10C etc)

#### Y-Axis: 
On Y-Axis, it shows the count of kids registered in the system in this class/std.

### Gender wise Registration

#### Logic:
This is a bar graph. This shows the number of kids registered in the system by gender. (Male, Female, Other)

#### Metabse: 
[Bar Graph - Gender wise Registration](https://reporting.avniproject.org/question/579)

#### X-Axis:
On X-Axis, Gender is shown (Male, Female, Other)

#### Y-Axis: 
On Y-Axis, it shows the count of kids registered in the system with the particular Gender.

### Streamwise Registration

#### Logic:
This is a bar graph. This shows the number of kids registered in the system by the stream they are studying. (Medical, Science, Art, Commerce, Not applicable).

#### Metabse: [Bar Graph - Stream wise Registration](https://reporting.avniproject.org/question/578)

#### X-Axis:
On X-Axis, streams are shown (Medical, Science, Art, Commerce, Not Applicable).

#### Y-Axis: 
On Y-Axis, it shows the count of kids registered in the system, studying in particular stream.

### Line List of Children registered

**Purpose of the report:** 

**Logic for data:** 
This is the list of all the students/kids registered in the system.

**Title of Report in Metabase**: [Line List of children registered](https://reporting.avniproject.org/question/556)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|S. No.|This is the serial number|
|Name of student|Name of student filled in system (firstname + last name)|
|Parent's Name|Name of the parent of student|
|DOB|Date of birth of student|
|Age in years|Age of student based on DOB or provided by student|
|StudentID|Student id provided in registration form|
|Registration Date|Date of registration|
|Gender|Gender of the student (male, female, other)|
|Class(+Section)|Class and section of student filled in registration form|
|Category(Reservation)|Caste category student belongs to (general, OBC, SC, ST)|
|Stream|Study stream of the student (medical, science, art, commerce)|

**Filters:** 

Gender: dropdown filter with gender options

Category: dropdown filter with caste category options

Class: dropdown filter with class options

Stream: dropdown filter with the stream option

StudentID: This is a text filter, put the student and run the report.

Registration Date: User can select the date of registration and it ill show all the students got registered on that date.
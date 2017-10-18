## Class diagram
**Event**
* id
* name
* date
* location
* description
* image

**Timeline**
* id
* name

**Commentary**
* id
* text
* date

**User**
* id
* name
* mail
* password

**Teacher**

**Student**

**Group**
* id
* name

**Relationships**
* Event : Timeline m:n
* Student : Group m:n
* User : Commentary 1:n
* Group : Timeline 1:n
* Timeline : Commentary 1:n

## Use case: 
**User:**
* views Timeline
* comments Timeline
* views comments 

**Teacher:**
* adds group
* adds event
* creates timeline
* adds timeline to group
* enrolls student/s in group
* list students

**Student:**
* sees timeline in his group
 
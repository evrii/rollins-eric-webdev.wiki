# Project Description

## Problem Statement
Open education has come a long way in the last decade. With resources, such as MIT OpenCourseWare and Khan Academy, interested students can learn numerous different topics at home and for free. While these resources are useful, they lack the cohesion and structured progression of formal education. 

## High Level Proposed Solution
The next step in open education is to organize available courses and resources into easily consumable education plans. With the Open Education API as its backbone, this project will make it so that users no longer have to approach a course blindly. Instead they will be able to use curated education plans in order to teach themselves not just a particular course but also courses deemed as prerequisites.

## Domain Objects

### Curriculum 
A curriculum is a plan of learning a particular topic.
#### Relationships:
1. Relationship: A curriculum consists of many courses.
1. Relationship: A curriculum consists of many lectures.

### Course
A course is an online class with all of its supporting documents.
#### Relationships:
1. Relationship: A course can be a prerequisite to another course.
1. Relationship: A course can be part of many curricula.

### Lecture
A lecture is a link to a self contained lesson. This could be a video or a document.
#### Relationships:
1. Relationship: A lecture can be a prerequisite to a course
1. Relationship: A lecture can be part of many curricula.

## User Types

### Student
A student is a user who learns a subject through the use of a curriculum.
#### Goals
1. Goal: A student can find curricula relating to a particular topic. 
1. Goal: A user can bookmark a curriculum.
1. Goal: A user can mark progression through a particular curriculum.

#### Relationships
##### Relationships with Users
1. Relationship: A student can message a curator.
1. Relationship: A student can follow another student's progress.

##### Relationships with Domain Objects
1. Relationship: A student can mark many courses as completed.
1. Relationship: A student can leave a comments on a curriculum.

### Curator
A curator makes curricula of courses and lectures to help students learn a topic.
#### Goals
1. Goal: A curator should be able to create a new curriculum.
1. Goal: A curator should be able to modify a curriculum.
1. Goal: A curator should be able to recommend curricula to students.

#### Relationships
##### Relationships with Users
1. Relationship: A curator can recommend curricula to many students.
1. Relationship: A curator can message teachers.

##### Relationships with Domain Objects
1. Relationship: A curator can create many curricula.
1. Relationship: A curator can add/remove courses from curricula.
1. Relationship: A curator can mark a course as a prerequisite of another course.

### Teacher
A teacher creates and submits content.
#### Goals
1. Goal: A teacher should be able to add searchable content.
1. Goal: A teacher should be able to request a curriculum.
1. Goal: A teacher should be able to comment on all curricula that he contributes.

#### Relationships
##### Relationships with Users
1. Relationship: A teacher should be able request a curriculum from a curator.
1. Relationship: A teacher should be able to congratulate students. 

##### Relationships with Domain Objects
1. Relationship: A teacher authors many courses.
1. Relationship: A teacher is a contributor for many curricula.
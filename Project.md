# Project Description

## Problem Statement
Open education has come a long way in the last decade. With resources, such as MIT OpenCourseWare and Khan Academy, interested students can learn numerous different topics at home and for free. While these resources are useful, they lack the cohesion and structured progression of formal education. 

## High Level Proposed Solution
The next step in open education is to organize available courses and resources into easily consumable education plans. With the Open Education API as its backbone, this project will make it so that users no longer have to approach a course blindly. Instead they will be able to use curated education plans in order to teach themselves not just a particular course but also courses deemed as prerequisites.

## Domain Objects

### Schedule
A schedule is a plan of learning a particular topic.
#### Relationships:
1. Relationship: A schedule consists of many courses.
1. Relationship: A schedule consists of many lectures.

### Course
A course is an online class with all of its supporting documents.
#### Relationships:
1. Relationship: A course can be a prerequisite to another course.
1. Relationship: A course can be part of many schedules.

### Lecture
A lecture is a link to a self contained lesson. This could be a video or a document.
#### Relationships:
1. Relationship: A lecture can be a prerequisite to a course
1. Relationship: A lecture can be part of many schedules.

## User Types

### Student
A student is a user who learns a subject through the use of a schedule.
#### Goals
1. Goal: A student can find schedules relating to a particular topic. 
1. Goal: A user can bookmark a schedule.
1. Goal: A user can mark progression through a particular schedule.

#### Relationships
##### Relationships with Users
1. Relationship: 
1. Relationship:

##### Relationships with Domain Objects
1. Relationship:
1. Relationship:

### Curator
#### Goals
1. Goal:
1. Goal:
1. Goal:

#### Relationships
##### Relationships with Users
1. Relationship:
1. Relationship:

##### Relationships with Domain Objects
1. Relationship:
1. Relationship:

### Teacher
#### Goals
1. Goal:
1. Goal:
1. Goal:

#### Relationships
##### Relationships with Users
1. Relationship:
1. Relationship:

##### Relationships with Domain Objects
1. Relationship:
1. Relationship:
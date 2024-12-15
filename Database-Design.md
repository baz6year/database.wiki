**DATABASE SCHEMA**

**Entity-Relationship (E-R) Model**

<img width="1440" alt="Снимок экрана 2024-12-11 в 15 14 05" src="https://github.com/user-attachments/assets/ddfd116b-6aa6-4efa-ad2a-8d78d8ac37ec" />

**Relational Model**

<img width="1440" alt="Снимок экрана 2024-12-11 в 16 19 41" src="https://github.com/user-attachments/assets/90f8f42c-8949-4045-b912-0b6066f453bb" />

**Sample SQL queries :**

Retrieve all records from the schedule table.
select * from schedule;

Calculate the average score from the rating table.
select avg(score) from rating;

Retrieve a list of events with scores greater than or equal to 90.
select event_name from rating where score >= 90;

Find the event(s) with the highest score.
select * from rating where score = (select MAX(score) from rating);

Retrieve all events led by 'Mr Evans'
select * from schedule where leader = 'Mr Evans';

Count the number of events scheduled on '20 May'.
select count(*) as event_count from schedule where event_date = '20 May'


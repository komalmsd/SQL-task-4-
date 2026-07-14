DROP TABLE IF EXISTS enrollments;
DROP TABLE IF EXISTS courses;
DROP TABLE IF EXISTS students;

CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    student_name TEXT NOT NULL,
    gender TEXT NOT NULL
);
CREATE TABLE courses (
    course_id INTEGER PRIMARY KEY,
    course_name TEXT NOT NULL
);
CREATE TABLE enrollments (
    enrollment_id INTEGER PRIMARY KEY,
    student_id INTEGER,
    course_id INTEGER,
    grade INTEGER,
    semester INTEGER,
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
INSERT INTO students VALUES
(1,'Rahul','Male'),
(2,'Priya','Female'),
(3,'Arjun','Male'),
(4,'Sneha','Female'),
(5,'Kiran','Male');
INSERT INTO courses VALUES
(101,'DBMS'),
(102,'Java'),
(103,'Python');
INSERT INTO enrollments VALUES
(1,1,101,85,1),
(2,1,102,78,1),
(3,1,103,90,1),
(4,2,101,92,1),
(5,2,102,95,1),
(6,2,103,91,1),
(7,3,101,70,1),
(8,3,102,75,1),
(9,4,101,88,1),
(10,4,102,84,1),
(11,4,103,91,1),
(12,5,102,60,1),
(13,5,103,65,1);
SELECT
    s.gender,
    ROUND(AVG(e.grade),2) AS average_grade
FROM students s
JOIN enrollments e
ON s.student_id = e.student_id
GROUP BY s.gender;

SELECT
    c.course_name,
    ROUND(
        SUM(CASE WHEN e.grade >= 40 THEN 1 ELSE 0 END) * 100.0 / COUNT(*),
        2
    ) AS pass_percentage
FROM courses c
JOIN enrollments e
ON c.course_id = e.course_id
GROUP BY c.course_name;
SELECT
    s.student_name,
    ROUND(AVG(e.grade),2) AS average_grade
FROM students s
JOIN enrollments e
ON s.student_id = e.student_id
GROUP BY s.student_id, s.student_name
ORDER BY average_grade DESC
LIMIT 3;


SELECT
    s.student_name,
    COUNT(e.course_id) AS total_courses
FROM students s
JOIN enrollments e
ON s.student_id = e.student_id
GROUP BY s.student_id, s.student_name
HAVING COUNT(e.course_id) > 2;

SELECT
    s.student_name,
    e1.course_id,
    e1.grade AS previous_grade,
    e2.grade AS current_grade
FROM enrollments e1
JOIN enrollments e2
ON e1.student_id = e2.student_id
AND e1.course_id = e2.course_id
AND e2.semester = e1.semester + 1
JOIN students s
ON s.student_id = e1.student_id
WHERE e2.grade > e1.grade;

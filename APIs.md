# API info

***

## Desc: A list of table model's APIs with the following info:
1. URL
1. Model Fields
1. JSON result

***


## Teachers

URL: "api/teachers/"

Model Fields:
* first_name
* last_name
* mail

JSON result:
[
    {
        "id": 1,
        "first_name": "Adrian",
        "last_name": "Marin",
        "mail": "[adrian.marin@gmail.com](mailto:adrian.marin@gmail.com)"
    },
    {
        "id": 2,
        "first_name": "Danut",
        "last_name": "Nicolin",
        "mail": "[danut.nicolin@gmail.com](mailto:danut.nicolin@gmail.com)"
    },
    {
        "id": 3,
        "first_name": "Marius",
        "last_name": "Cristian",
        "mail": "[cristian.marius@gmail.com](mailto:cristian.marius@gmail.com)"
    }
]

***
## Teacher info

URL: "api/teachers/<id>"

Model Fields:
* first_name
* last_name
* mail

JSON result:
{
    "id": 1,
    "first_name": "Adrian",
    "last_name": "Marin",
    "mail": "[adrian.marin@gmail.com](mailto:adrian.marin@gmail.com)"
}

***
## Classrooms

URL: "api/classrooms/"

Model Fields:
* year
* letter
* classroom

JSON result:
[
    {
        "id": 1,
        "year": 12,
        "letter": "A",
        "classroom": "12-A"
    },
    {
        "id": 3,
        "year": 10,
        "letter": "C",
        "classroom": "10-C"
    },
    {
        "id": 4,
        "year": 9,
        "letter": "I",
        "classroom": "9-I"
    }
]

***
## Classroom info

URL: "api/classrooms/<id>"

Model Fields:
* year
* letter
* classroom

JSON result:
{
    "id": 1,
    "year": 12,
    "letter": "A",
    "classroom": "12-A"
}

***
## Subjects

URL: "api/subjects/"

Model Fields:
* subject_name

JSON result:
[
    {
        "id": 1,
        "subject_name": "English"
    },
    {
        "id": 2,
        "subject_name": "Mathematics"
    },
    {
        "id": 3,
        "subject_name": "Chemistry"
    }
]

***
## Subect info

URL: "api/subjects/<id>"

Model Fields:
* subject_name

JSON result:
{
    "id": 1,
    "subject_name": "English"
}

***
## Students

URL: "api/students/"

Model Fields:
* first_name
* last_name
* class_id
* student_classroom

JSON result:
[
    {
        "id": 1,
        "first_name": "Alexandru",
        "last_name": "Costache",
        "class_id": 1,
        "student_classroom": "XII-A"
    }
]

***
## Student info

URL: "api/students/<id>"

Model Fields:
* first_name
* last_name
* class_id
* student_classroom

JSON result:
{
    "id": 1,
    "first_name": "Alexandru",
    "last_name": "Costache",
    "class_id": 1,
    "student_classroom": "XII-A"
}

***
## Class-assignment

URL: "api/class-assignment/"

Model Fields:
* class_id
* classroom
* subject_id
* subject
* teacher_id
* teacher

JSON result:
[
    {
        "id": 2,
        "class_id": 1,
        "classroom": "XII-A",
        "subject_id": 2,
        "subject": "Mathematics",
        "teacher_id": 2,
        "teacher": "Danut Nicolin"
    },
    {
        "id": 3,
        "class_id": 1,
        "classroom": "XII-A",
        "subject_id": 3,
        "subject": "Chemistry",
        "teacher_id": 2,
        "teacher": "Danut Nicolin"
    },
    {
        "id": 4,
        "class_id": 1,
        "classroom": "XII-A",
        "subject_id": 1,
        "subject": "English",
        "teacher_id": 1,
        "teacher": "Adrian Marin"
    },
    {
        "id": 5,
        "class_id": 3,
        "classroom": "X-C",
        "subject_id": 3,
        "subject": "Chemistry",
        "teacher_id": 1,
        "teacher": "Adrian Marin"
    }
]

***
## Class-assignment info

URL: "api/class-assignment/<id>"

Model Fields:
* class_id
* classroom
* subject_id
* subject
* teacher_id
* teacher

JSON result:
{
    "id": 2,
    "class_id": 1,
    "classroom": "XII-A",
    "subject_id": 2,
    "subject": "Mathematics",
    "teacher_id": 2,
    "teacher": "Danut Nicolin"
}

***
## Timetable

URL: "api/timetable/"

Model Fields:
* day
* day_name
* hour
* hour_time
* class_id
* teacher
* classroom
* subject_id
* subject

JSON result:
[
    {
        "id": 4,
        "day": 1,
        "day_name": "Luni",
        "hour": 1,
        "hour_time": "07:30 - 08:20",
        "class_id": 1,
        "classroom": "XII-A",
        "subject_id": 3,
        "subject": "Chemistry"
    },
    {
        "id": 5,
        "day": 1,
        "day_name": "Luni",
        "hour": 2,
        "hour_time": "08:30 - 09:20",
        "class_id": 1,
        "classroom": "XII-A",
        "subject_id": 2,
        "subject": "Mathematics"
    },
    {
        "id": 6,
        "day": 1,
        "day_name": "Luni",
        "hour": 12,
        "hour_time": "18:30 - 19:20",
        "class_id": 3,
        "classroom": "X-C",
        "subject_id": 2,
        "subject": "Mathematics"
    }
]

***
## Timetable info

URL: "api/timetable/<id>"

Model Fields:
* class_id
* classroom
* subject_id
* subject
* teacher_id
* teacher

JSON result:
{
    "id": 6,
    "day": 1,
    "day_name": "Luni",
    "hour": 12,
    "hour_time": "18:30 - 19:20",
    "class_id": 3,
    "classroom": "X-C",
    "subject_id": 2,
    "subject": "Mathematics"
}

***
## Grades

URL: "api/grades/"

Model Fields:
* class_id
* classroom
* subject_id
* subject
* student_id
* student
* grade

JSON result:
[
    {
        "id": 1,
        "class_id": 1,
        "classroom": "XII-A",
        "subject_id": 2,
        "subject": "Mathematics",
        "student_id": 1,
        "student": "Alexandru Costache",
        "grade": 9
    }
]

***
## Grades info

URL: "api/grades/<id>"

Model Fields:
* class_id
* classroom
* subject_id
* subject
* student_id
* student
* grade

JSON result:
{
    "id": 1,
    "class_id": 1,
    "classroom": "XII-A",
    "subject_id": 2,
    "subject": "Mathematics",
    "student_id": 1,
    "student": "Alexandru Costache",
    "grade": 9
}

***
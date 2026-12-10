CS216L Data Structures Lab - Semester Project
Group G08 - Project P6: Course Registration and Prerequisite Planner

GROUP MEMBERS
  Mahad Munir       (2502080)  Group Leader - Module 1: linear structures, menu, validation, files, dataset
  Abdullah Ghaffar  (241423)   Module 2: hash table, course graph, topological plans, cycle detection
  Zain Abdullah     (2504633)  Module 3: AVL tree, students, enrolment rules, waitlists, reports

DATA STRUCTURES (all written from scratch, no STL containers or algorithms)
  CourseGraph   directed graph (adjacency lists)  courses and prerequisites
  HashTable     separate chaining, auto-resize    course code -> Course, course code -> vertex
  AVLTree       self-balancing BST                students by ID
  Queue         linked FIFO                       waitlist of every section, Kahn's algorithm
  LinkedList    singly linked                     adjacency lists, rosters, enrolments, history
  Stack         linked LIFO                       iterative DFS and cycle path

FEATURES
  - Courses and prerequisites stored as a directed graph
  - Topological order (Kahn) and a semester-wise study plan with a credit cap,
    for the whole degree or personalised for one student
  - Students stored in an AVL tree (add, remove, search, sorted listing)
  - Enrolment checks prerequisites, credit-hour limit and timetable clashes
  - Waitlist queue for every full section; a dropped seat goes automatically
    to the next eligible student (first come, first served)
  - Advanced: circular prerequisites detected and the exact cycle printed
    (e.g. CS101 -> CS201 -> CS251 -> CS101); timetable clashes detected on
    registration
  - All data saved to / loaded from data/courses.txt and data/students.txt

COMPILE (from the project root, g++ C++17)
  g++ -std=c++17 -Wall -Iinclude src/*.cpp -o registration
  g++ -std=c++17 data/generator.cpp -o generator
  g++ -std=c++17 -static -Iinclude src/tests/test_runner.cpp src/Course.cpp src/CourseGraph.cpp src/Student.cpp src/RegistrationSystem.cpp src/CatalogManager.cpp src/Persistence.cpp src/InputUtils.cpp -o run_tests
  (or simply run build.bat on Windows)

RUN (from the project root, so the program finds the data folder)
  1. generator            writes 1200 students, 64 courses, ~130 sections, ~85
                          prerequisites and ~2800 registration requests to data/
                          optional: generator <students> <seed> <folder>
  2. registration         menu-driven program; loads data/ at start, saves on exit
  3. run_tests            17 automated test cases incl. memory-leak counting

  To use another dataset: main menu option 6 and give the folder that holds
  courses.txt and students.txt (format described at the top of src/Persistence.cpp).

GITHUB REPOSITORY:  <add link>
DEMO VIDEO:         <add link>

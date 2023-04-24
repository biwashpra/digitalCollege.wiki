1) Authentication module: This module oversees user authentication and 
authentication. It consists of following components:
a. Login and Registration components: Yup and Formik is used to handle the 
system’s login and registration operation of our system. Formik offers both 
synchronous and asynchronous form and field validation and also includes built 
in support for schema-based form level validation using Yup.
b. User model: This model describes the user schema and allows access to the 
MongoDB database user’s data.
1) Student module: This model is responsible for overseeing student-related 
activities. It consists of following components:
a. Student Profile: This component provides the logged in specific student data. 
It allows students to view their respective profile picture and registered data.
b. Book List: This component is as simple as it sounds. It allows students to view 
the subject and list of books that are specific to their academics.
c. Student model: This model describes the student schema and gives us access 
to student data in MongoDB database.
2) Student Attendance module: It includes components that handle student 
attendance procedures. It consists of following components:
a. Attendance component: It consists of QR code creation using API and 
verification with collaboration of geolocation tracking technology to avoid 
fraudulent attendance. It allows students to view their respective attendance 
report in the student dashboard.
b. Attendance model: This model provides access to the MongoDB database’s 
attendance data and explains the attendance schema.
3) Online Fee Payment module: This model oversees all online fee payment related 
operations. It consists of following elements:
a. Payment method: This component handles payment-related operations for 
students to pay online using KHALTI (an online payment platform in Nepal). It 
allows us to pay and view all payments made online.
30
b. Payment model: This model describes the payment structure and gives us 
access to the payment data in MongoDB database.
4) Admin module: This model is in charge of controlling the system as well as userrelated activities. It consists of following components:
a. Student List component: It displays the list of all students and lets the admin 
execute CRUD operation, and search operation on student data.
b. Notice component: This component handles notices and announcement related 
operations for students to view shared by administrators. It allows admin to add 
notice and view all notices published to date.
c. Admin module: This model specifies the admin login schema in MongoDB 
database.


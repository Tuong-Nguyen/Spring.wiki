# Description
* Build an web application that allows user register and enroll a course. 
* A logged user can view his registered courses list and unenroll them only.
* Hard-coded admin account, only admin can add course info.
# Models
## User
* ID
* Username
* Password
* Email
* Birthday
* Gender
## Course
* ID
* Title
* Description
* StartDate
* EndDate
* Pax
* IsActive
## Enrollment
* ID
* User
* Course
* EnrollDate
* Status (None, Approved, Rejected)
## Lesson
* ID
* Title
* Time

# Pages
## User
* Login
* Register
* View/update user's detail (Tao)
* View/unenroll user's courses (Tao)
* List/find/view/enroll a course

## Admin
* List/find/add/update/delete course (Kim)
* Add/remove lessons to course (Kim)
* Approve/reject enrollment (Tao)

# Wire frames
## Register and Login
![Register](https://www.researchgate.net/profile/Jesus_Sanchez_Cuadrado/publication/283526120/figure/fig12/AS:307259440680968@1450267767530/Figure-A29-Wireframe-for-the-%27search%27-screen.png)
![Login](http://www.welie.com/patterns/images/login-wf.gif)
## Course catalog
![Course catalog](http://www.malloryhaackdesign.com/img/portfolio/beo_wireframe.jpg)

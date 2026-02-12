# COURSES PLATFORM

## OBJECTIVE
Allow a person who dictates courses (teacher from now on) to have a platform to deliver them to her audience. Each course has a price that has to be paid by the student. 

## DESIGN
- Spanish (AR) language for the UI.
- Light colored background with chocolate accents (hex #7B3F00 and similar tones)
- Use very soft gradients and shadows in backgrounds, headers, footers, menus, etc.
- Simple, minimalistic and intuitive UI. Avoid clutter of too much text/information when possible.

## FUNCTIONALITY

### ABOUT THE TEACHER
- The system will allow the teacher to write some information about herself with pictures and videos. 
- Allow the teacher to set the layout for this "About me" page.

### COURSES
- Divided by modules. The intro (module 0)could be always free to let the students take a glimpse of the content.
- Allow the teacher to set discounts
- The material for each course/module can be in various formats: PDF, DOCX, PPTX, XLSX, etc.
- Each module can include one or more videos. The videos should be hosted in a CDN and embedded in the app
- Try to prevent students from downloading videos from the site.
- The teacher can define for each course additionally and optionally:
    - Summary: Allow the use of simple text or bullet points
    - Full description with images (allow the teacher to arrange where the text go and where the images go)
    - Table of contents
    - Duration: Estimated hours
    - Availability: expiration day for the student to see the course (or unlimited if desired by the teacher)
    - Pre-requisites (bullet points): what the student needs to know or have before taking the course.

### TESTS
- Allow the creation of tests (optional) for each course
- Number and type of questions to be defined by the teacher
- Limited time to complete the test
- Limited retries defined by the teacher
- Number of correct answers to approve defined by the teacher

### CERTIFICATIONS
- Emit a certificate for the user that completed a course. If the course has a test, the student must pass it before getting the certification.

### PAYMENTS
- Integrate with Mercado Pago
- Allow the teacher (optionally) to set some sort of "money back guaranty" for students that are not happy with the course bought. 
- The currency will always be Pesos (AR)

### RATINGS
- The student that takes a course and finishes it, can give it a rating. Maybe divide the rating into categories like a survey, but not too many. Max 5 categories. Also allow the students to leave comments together with the rating they gave.
- Allow the teacher to reply to comments (only one reply, not a conversation)

### STATISTICS
- Show the teacher statistics of views, ratings, sales, etc of her courses.

### FAQ
- Defined by the teacher

## **Question Generator**
### **Project Overview**
The Question Generator is a web application developed using _HTML, CSS, Python_ and _API_ integration. 
The application allows students to enter a subject, topic, and number of questions they would like to generate. 

The system processes the request and displays study questions related to the selected topic.

The project demonstrates how frontend and backend technologies work together to create an interactive educational tool. 

The application uses _HTML_ and _CSS_ for designing the user interface that users will interact with. 
It uses _Python_ as the main language (_the brain_) behind the web server, and _API_ to generate study questions by connecting and fetching the generated questions from the external core engine.

### **Steps / Approach**
1. A new PyCharm project named _Question Generator_ was created to serve as the development workspace.


2. A static folder was created containing an _index.html_ file which serves as the user interface where users interact with the application.

    A form was developed to collect the following user inputs: _Subject, Topic and Number of Questions_. These inputs allow users to customise the questions they wish to generate.


3. A _style.css_ file was created and linked to the _HTML_ page to improve the visual appearance and user experience of the application.


4. A _FastAPI_ application was created in _main.py_ and initialized using: _app = FastAPI()_.
This serves as the backend of the application.


5. _FastAPI_ was configured to serve the _HTML_ and _CSS_ files, allowing the frontend to be displayed through the web application and _build_page()_ function was developed to load the _HTML_ file and dynamically insert generated results into the page.


6. Two routes were implemented: _GET /_, which displays the homepage and _POST /generate_, which processes user requests and generates questions.

    The application sends user requests to the _StartoCode Question Generator API_ using the _Python_ requests library.


7. The _API_ response is processed and converted into a format suitable for display on the webpage. The generated questions are displayed dynamically on the webpage using *HTML* Response.

### Future Improvements
1. Support different question formats such as multiple-choice, true/false, fill-in-the-blank, and short-answer questions and 
allow students to download generated questions in PDF or Word format for offline study.


2. Implement a user authentication system where students can create accounts and save their generated questions and develop a question bank and database to store previously generated questions for future use.


3. Introduce difficulty levels such as Beginner, Intermediate, and Advanced to support different learning needs.


4. Expand the application into a comprehensive educational platform that supports multiple subjects, interactive quizzes, automated grading, and personalised learning recommendations.


5. Improve the user interface and responsiveness to ensure a seamless experience across desktop, tablet, and mobile devices.

### Built by **_Wilfreda Akuokua Koufie_**

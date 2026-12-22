# To-Do App

A simple To-Do application that provides basic CRUD functionalities along with additional features for task management.

### Table of Contents

- [Development](#development)
- [Functionality](#functionality)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

### Development

---

The application is built using Angular, Bootstrap, and SASS for the frontend, while .NET serves as the backend framework. MS SQL is utilized as the database to store tasks. The frontend communicates with the backend through the `ToDoService`, which sends requests to the server and receives responses. The toastr service provides feedback on the state of these requests; if an error occurs, a red notification box will appear to indicate that something went wrong.

### Functionality

---

The application features two main tables:

- **Current Tasks Table**: Located on the left side, this table displays the list of current tasks. Users can read the data, modify a single task, delete a task, or mark a task as done (note: the "done" status is still in development, as tasks will revert to unchecked upon page refresh).
  
- **Add/Edit Task Table**: On the right side, this table allows users to input task data. It is essential that the data entered is valid; otherwise, the task will not be added to the list.

### Installation

---

To set up the project locally, follow these steps:

1. Clone the repository:
   git clone https://github.com/nubaid-asif/To-Do-App-ASP.net.git
2. Navigate to the project directory:
   cd to-do-app
3. Install the necessary dependencies:
   npm install
4. Set up the backend by following the instructions in the backend directory.

### Usage

---

To run the application, use the following command:
ng serve
Open your browser and navigate to `http://localhost:4200` to view the application in action.

### Contributing

---

Contributions are welcome! If you would like to contribute to the project, please follow these steps:

1. Fork the repository.
2. Create a new branch (`git checkout -b feature/YourFeature`).
3. Make your changes and commit them (`git commit -m 'Add some feature'`).
4. Push to the branch (`git push origin feature/YourFeature`).
5. Open a pull request.

### License

---

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

Feel free to reach out if you have any questions or need further assistance!

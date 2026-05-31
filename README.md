# FileForge — Simple File Handling App 📂

A simple Python-based File Handling application that demonstrates CRUD (Create, Read, Update, Delete) operations through both a Command-Line Interface (CLI) and a modern Streamlit Web Interface.

## Features

### 🌐 Streamlit Web App

* Create new text files
* Read file contents
* Update existing files
* Delete files
* Clean and user-friendly interface
* Automatic file storage management
* Duplicate filename protection

### 💻 Command-Line Interface

* Lightweight and easy to use
* Menu-driven interaction
* Create, read, update, and delete files directly from the terminal

---

## Project Structure

```text
FileForge/
│
├── app.py                 # Streamlit web application
├── main.py                # CLI file manager
├── README.md              # Project documentation
│
└── fileforge_files/       # Storage directory for created files
```

---

## Technologies Used

* Python 3.8+
* Streamlit

---

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd FileForge
```

### 2. Install Dependencies

```bash
pip install streamlit
```

---

## Running the Web Application

Launch the Streamlit interface:

```bash
streamlit run app.py
```

After execution, open the local URL displayed in the terminal:

```text
http://localhost:8501
```

---

## Running the CLI Version

Execute:

```bash
python main.py
```

Follow the menu options displayed in the terminal.

---

## File Storage

### Streamlit Version

Files are stored automatically inside:

```text
fileforge_files/
```

### CLI Version

Files are stored relative to the directory from which the script is executed.

---

## Example Use Cases

* Learning Python file handling
* Understanding CRUD operations
* Beginner Streamlit projects
* Educational demonstrations
* Basic file management tasks

---

## License

This project is open-source and available for educational and personal use.

For suggestions, improvements, or contributions, feel free to fork the project and submit a pull request.

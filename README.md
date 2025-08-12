# oddball-code-challenge-repo-1755013785109

# Coding Challenge

## Problem Description
You are tasked with developing a simple task management application that allows users to create, retrieve, update, and delete tasks. Each task should have an ID, a title, a description, and a status indicating whether it is completed or not.

## Requirements
1. Implement the following functionalities:
   - **Create a Task**: Add a new task with a unique ID, title, description, and default status (not completed).
   - **Retrieve Tasks**: Get a list of all tasks or a specific task by its ID.
   - **Update a Task**: Modify the title, description, or status of an existing task.
   - **Delete a Task**: Remove a task based on its ID.

2. The application should handle potential errors:
   - Attempting to update or delete a task that doesn't exist should return a meaningful error message.
   - Provide input validation for task fields.

3. Write unit tests for each method in your application to ensure they work as expected.

## Technical Specifications
- Use Python for implementation.
- The project should be structured in a way that separates the application logic from the data storage.
- You can use an in-memory data structure (like a list or dictionary) for storing the tasks.

## Evaluation Criteria
- **Functionality**: Does the application meet the requirements outlined above?
- **Code Quality**: Is the code well-structured, modular, and readable? Are best practices followed?
- **Error Handling**: Are edge cases and potential errors properly handled?
- **Testing**: Are there sufficient unit tests, and do they cover the major functionalities?

## Submission Instructions
1. Fork this repository and clone it to your local machine.
2. Implement the task management application in Python.
3. Include your unit tests in a separate file.
4. Push your changes to your forked repository.
5. Create a pull request to submit your solution.

## Starter Code
Below are the starter files for you to begin your implementation. Each file contains some bugs that you need to identify and fix.

### `task_manager.py`
```python
class Task:
    def __init__(self, id, title, description):
        self.id = id
        self.title = title
        self.description = description
        self.completed = False  # Default status

class TaskManager:
    def __init__(self):
        self.tasks = {}

    def create_task(self, title, description):
        task_id = len(self.tasks) + 1
        new_task = Task(task_id, title, description)
        self.tasks[task_id] = new_task
        return new_task

    def retrieve_task(self, task_id):
        return self.tasks.get(task_id, "Task not found.")

    def update_task(self, task_id, title=None, description=None, completed=None):
        task = self.retrieve_task(task_id)
        if task == "Task not found.":
            return task
        if title is not None:
            task.title = title
        if description is not None:
            task.description = description
        if completed is not None:
            task.completed = completed
        return task

    def delete_task(self, task_id):
        if task_id in self.tasks:
            del self.tasks[task_id]
            return "Task deleted."
        return "Task not found."
```

### `test_task_manager.py`
```python
import unittest
from task_manager import TaskManager

class TestTaskManager(unittest.TestCase):
    def setUp(self):
        self.manager = TaskManager()

    def test_create_task(self):
        task = self.manager.create_task("Test Task", "Test Description")
        self.assertEqual(task.title, "Test Task")
        self.assertEqual(task.description, "Test Description")
        self.assertFalse(task.completed)

    def test_retrieve_task(self):
        task = self.manager.create_task("Retrieve Task", "Retrieve Description")
        retrieved = self.manager.retrieve_task(task.id)
        self.assertEqual(retrieved.title, "Retrieve Task")

    def test_update_task(self):
        task = self.manager.create_task("Update Task", "Update Description")
        updated_task = self.manager.update_task(task.id, title="Updated Task", completed=True)
        self.assertEqual(updated_task.title, "Updated Task")
        self.assertTrue(updated_task.completed)

    def test_delete_task(self):
        task = self.manager.create_task("Delete Task", "Delete Description")
        response = self.manager.delete_task(task.id)
        self.assertEqual(response, "Task deleted.")
        self.assertEqual(self.manager.retrieve_task(task.id), "Task not found.")

if __name__ == "__main__":
    unittest.main()
```

### Instructions
- Review the provided starter code for the task manager application and the corresponding tests.
- Identify and fix any bugs present in the code.
- Implement the required functionalities according to the specifications.
- Create your unit tests to validate the functionality.
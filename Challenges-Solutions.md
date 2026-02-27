# Challenges & Solutions

## Challenges Log

#Challenge: Cross-Directory Path & Dependency Management

#Area: Project Structure

#Severity: Low/Med

#Description: after merging the frontend and backend into one repository, relative file paths and terminal commands (like npm install) stopped working because the root directory had changed.

#Impact: initial confusion when running scripts; team members were trying to run backend commands from the root folder instead of the subfolders.

#Root Cause: moving from a single-folder setup to a nested /frontend and /backend structure changes the "working directory" for all commands.

#Solution: updated the documentation to explicitly state that users must cd (change directory) into the specific folder before running installation or start scripts.

#Lessons Learned: standardize the directory naming early and ensure the README clearly outlines the navigation steps for the new structure.




# Permissions Model

User permissions in RT+ are currently split into three types:
* System Level Permissions
* Team Access and Management Permissions
* Skill Package Management Permissions

# Implementation

Each permission type is recorded in a it's own table with foreign key references to the applicable object and user.

# List of restrictions

The following is a list of access or actions that require authorisation (as opposed to simply requiring authentication.

## System Admin
The `system:admin` permission provides access to all data and allows any action with some additional actions only available to them:
* Create a Team
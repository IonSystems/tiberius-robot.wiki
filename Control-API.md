# Introduction

## Testing
The following commands will come in useful when testing an d debugging the control API:
- Send an HTTP GET request to the control API with an authorisation token:
    ```
    curl -v -H 'X-Auth-Token: dedeokdoe'  http://10.113.211.244:8000/motors?forwards=50
    ```
- Start the WSGI Server:
    ```
    python api.py
    ```
    OR
    ```
    python quickstart.py -a
    ```
## Missions
A Mission is a list of Tasks. Missions are designed by a user via the web interface.

## Tasks
A Task an abstract base class (ABC) created to allow the easy integration of simple tasks to a Tiberius mission. Each task must implement the following functions:

```
def runTask()

def pauseTask()

def resumeTask()
```
These are pretty self explanatory. Each task must be able to be paused, depending on what the task is doing, this may be easy or more difficult to do.
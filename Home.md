Welcome to the AirflowHandsOnTutorial wiki!

  * [History](#history)
  * [Overview](#overview)
  * [Basic Concepts](#basic-concepts)
    + [Tasks/Operators](#tasks-operators)
    + [DAG](#dag)
    + [DAG Files](#dag-files)
    + [XComs](#xcoms)
    + [Sensors](#sensors)
    + [Variables](#variables)
  * [Hands On Tutorial](#hands-on-tutorial)
    + [Prerequisites](#prerequisites)
    + [Deploying Airflow on docker compose](#deploying-airflow-on-docker-compose)



## History
Airflow was created by Airbnb in 2015. Their vision was to become a fully data-driven organization.  
Therefore, they regularly automated processes by writing scheduled batch jobs.   
To satisfy the need for a robust scheduling tool, they created and open-sourced Airflow with the idea that it would allow
them to quickly author, iterate on, and monitor their batch data pipelines.  
Since the first commit, Airflow has come a long way. The project joined the official Apache Foundation Incubator in 2016, where it lived and grew until it graduated as a top-level project on 2019.
On late 2020, Airflow 2.0 was released, bringing with it major upgrades and powerful new features. 

## Overview
- A platform for programmatically authoring, scheduling, and monitoring workflows
- Completely open source
- Airflow was originally created to solve the issues that come with long-running cron tasks and hefty scripts
- Airflow has readily available plugins for interacting with most common external systems. You can also create your own plugins as needed
Anything you can do in Python, you can do in Airflow

With Airflow, workflows are architected and expressed as Directed Acyclic Graphs (DAGs), with each node of the DAG representing a specific task

## Basic Concepts
### Tasks/Operators
Tasks are ideally independent pieces that don’t rely on information from another task.  
Operator class objects turn into tasks when they are run. Operator classes can be imported, and instantiating the class produces the class object.  
The instantiating (running the operator code) of that object is the task.

### DAG
DAG, or directed acyclic graphs, are a collection of all of the tasks, units of work, in the pipeline.  
The tasks are organized by their relationships and dependencies between each other.
Directed acyclic graph implies that your pipeline can only move forwards, not backwards.  
A task can retry, but a task can’t be rerun after it has completed and another task downstream has begun.  

![Fan in and fan out DAG example](https://github.com/OrSayag90/AirflowHandsOnTutorial/blob/d0b916f69bcd6058c0a10927b9b85b757e0e8da8/doc/images/Airflow_DAG.jpeg "Fan in/out DAG example")



### DAG Files
A DAG is defined in a Python script, which represents the DAGs structure (tasks and their dependencies) as code.  
The DAG files are located in Airflow’s DAG Folder.


### XComs
Ideally, tasks are independent of one another, but at times, that is impossible to do and tasks need to communicate.  
This intercommunication is done by an xcom (stands for “cross-communication”). XComs can be “pushed” (sent) or “pulled” (received) between tasks.  
You may need to push the return value of one task to the xcom table so that you can pull the value from the xcom table in the next task and use it as a parameter.

![XCom Example](https://github.com/OrSayag90/AirflowHandsOnTutorial/blob/d0b916f69bcd6058c0a10927b9b85b757e0e8da8/doc/images/Airflow_Xcom.jpeg "XCom Example")


### Sensors
Sensors are a special type of Operator that are designed to do exactly one thing - wait for something to occur.  
It can be time-based, or waiting for a file, or an external event, but all they do is wait until something happens,  
and then succeed so their downstream tasks can run.


### Variables

Variables are Airflow's runtime configuration concept - a general key/value store that is global and can be queried from your tasks,  
 and easily set via Airflow's user interface, or bulk-uploaded as a JSON file.



## Hands On Tutorial
### Prerequisites
1. Install Docker Community Edition (CE) on your workstation.
1. Configure your Docker instance to use 4.00 GB of memory for all containers to run properly.
1. Install Docker Compose v1.29.1 and newer on your workstation.

### Deploying Airflow on docker compose
1. Fetch docker-compose.yaml:  
        ```
        curl -LfO 'https://airflow.apache.org/docs/apache-airflow/2.2.0/docker-compose.yaml'
        ```  
        
    This file contains several service definitions:  
    
    **airflow-scheduler** - The scheduler monitors all tasks and DAGs, then triggers the task instances once their dependencies are complete.  
    **airflow-webserver** - The webserver is available at http://localhost:8080.  
    **airflow-worker** - The worker that executes the tasks given by the scheduler.  
    **airflow-init** - The initialization service.  
    **flower** - The flower app for monitoring the environment. It is available at http://localhost:5555.  
    **postgres** - The database.  
    **redis** - The redis - broker that forwards messages from scheduler to worker.  
    
    Some directories in the container are mounted, which means that their contents are synchronized between your computer and the container:
    
    **./dags** - you can put your DAG files here.  
    **./logs** - contains logs from task execution and scheduler.  
    **./plugins** - you can put your custom plugins here.  

2. Initialize the database:  
        ```
        docker-compose up airflow-init
        ```
        
3. Start all services:  
        ```
        docker-compose up
        ```
        
3. Stop airflow (when done):  
        ```
        docker-compose down
        ```    
        
3. Clean up (stop and delete containers, delete volumes with database data and download images):  
        ```
        docker-compose down --volumes --rmi all
        ```
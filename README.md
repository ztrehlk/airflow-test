# Airflow Example Run Through

Simply an example setup & instructions to get up and running on Airflow. Personal use as I explore this as an option for ETL processes.

## 1. Setup Airflow

### 1.1 Set up Linux

**Airflow is not compatiable with Windows**. Airflow uses *Unix-specific features* (like `fork`, certain file permissions, and process signlas).  

If you don't have WSL yet, install it:
```
wsl --install
```

Then open the "Ubuntu" app (or another Linux distro) from your Start Menu.

Set up python and your virtual environment in WSL.

First install python and virtual environments:
```
sudo apt update && sudo apt install python3-pip python3-venv
```
Then navigate to your folder where you want the virtual environment:
```
cd /mnt/c/Users/YourName/Documents/MyAirflowRepo
```
Now you're in the correct project folder — from here you can:
```
python3 -m venv env
source env/bin/activate
```

### 1.2 Install Airflow

Now that we have a virtual environment set up in our Linux terminal in the correct folder, run the following to install Airflow with the SQLite backend (simplest for local dev):
```
AIRFLOW_VERSION=2.9.1
PYTHON_VERSION="$(python --version | cut -d' ' -f2 | cut -d. -f1,2)"
CONSTRAINT_URL="https://raw.githubusercontent.com/apache/airflow/constraints-${AIRFLOW_VERSION}/constraints-${PYTHON_VERSION}.txt"

pip install "apache-airflow==${AIRFLOW_VERSION}" --constraint "${CONSTRAINT_URL}"
```

## 2. Set up directory structure

Create your project layout:
```
mkdir -p airflow_project/dags
cd airflow_project
```

## 3. Initialize Airflow
Inside `airflow_project/`, run:
```
export AIRFLOW_HOME=$(pwd)
airflow db init
```
This will:
* Create a airflow.cfg
* Set up the SQLite metadata database
* Create default folders


## 5. Create admin user

```
airflow users create \
    --username admin \
    --firstname Admin \
    --lastname User \
    --role Admin \
    --email admin@example.com \
    --password admin
```

## 6. Add a sample DAG

In `airflow_project/dags/hello_world_dag.py`:
```
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime

def print_hello():
    print("Hello, Airflow!")

with DAG(
    dag_id="hello_world",
    start_date=datetime(2024, 1, 1),
    schedule_interval="@daily",
    catchup=False
) as dag:
    task = PythonOperator(
        task_id="say_hello",
        python_callable=print_hello
    )
```




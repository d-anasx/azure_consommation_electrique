### Creating an Azure Storage Account named electricitystorageacc to store the electricity consumption dataset. Creating a container named data to organize the project files and uploading the original dataset, PJME_hourly.csv, into the input directory.

![alt text](<Capture d'écran 2026-11-25 095457.png>)

![alt text](<Capture d'écran 2026-11-25 100255.png>)

### Preparing the raw directory to store incoming data using a date-based folder structure (raw/YYYY/MM/DD/), ensuring proper organization of the original datasets

![alt text](image.png)

### Creating an Azure Data Factory instance named adf-electricity-forecast to manage and automate the data ingestion process.

![alt text](<Capture d'écran 2026-11-25 101201.png>)

### Configuring a linked service to establish the connection between Azure Data Factory and the storage account. Defining the source and destination datasets and implementing a pipeline using the Copy Data activity to transfer CSV files into the Data Lake.


![alt text](<Capture d'écran 2026-11-25 101531.png>)
![alt text](image-1.png)

### Creating an Azure Machine Learning workspace named ml-electricity-forecasting to manage the machine learning development and experimentation environment.

![alt text](<Capture d'écran 2026-11-25 111051.png>)

### Registering a datastore named datastore to establish access to the data stored in Azure Storage. Creating a data asset named data_asset from the CSV dataset to make it available for machine learning workflows.

![alt text](<Capture d'écran 2026-11-25 113941.png>)

### Setting up a compute cluster named ml-compute-cluster to provide the computational resources required for executing training experiments.

![alt text](<Capture d'écran 2026-11-25 114619.png>)

### Building a visual machine learning pipeline using Azure ML Designer and connecting the previously registered data asset as the input dataset.

![alt text](<Capture d'écran 2026-11-26 170542.png>)
![alt text](<Capture d'écran 2026-11-26 170605.png>)

### Converting the training workflow into a real-time inference pipeline using the Create inference pipeline → Real-time inference pipeline option in Azure ML Designer.

![alt text](<Capture d'écran 2026-11-27 124958.png>)








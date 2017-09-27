This extension can be used to save the content of a specific file within your artifact or source control into a variable.

![File Content to Variable Task](https://github.com/MaikvanderGaag/msft-vsts-extensions/blob/develop/docs/images/stream.png)

Within the task two parameters can be specified:
* Azure Subscription: The Azure Subscription were the Stream Analytics Job is hosted.
* Stream Analytics Job Name: The job name.
* Stream Analytics Query file: The query file within source control.
* Streaming Units: The streaming units of your transformation.
* Transformation Name: The name of the transformation (Default value of the transformation is 'Transformation')
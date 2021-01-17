Flow Extraction allows a user to extract flows for one or more specified Checkpoint Objects from a specified rule base and organize them in an Excel Spreadsheet.

For the script to work properly, a list of constraints need to be followed strictly.

## Running the script

Execute the ```main.py``` file in the corresponding project folder for the task that you want to run.

## Constraints

- You should provide the exact object name that you want to query
- Flows are extracted in the Network Layer with type access-layer ONLY
- Flows are exported to Excel file ONLY
- You need to have a folder named "out" in the root folder

## File Format

An Excel sheet needs to be supplied with a list of the objects that needs to be extracted.

The format of the Excel sheet should be as followed:

![user_data_excel](https://github.com/mervin16/Checkpoint-Automation/blob/master/screenshots/flow_extraction_file_format.png)


## Settings File

A settings file should be supplied where information such as the SMS IP, the API version etc.. can be fetched within the script.

The settings file should be of JSON format and supplied as follows:

```
{
    "sms": {
        "host": "X.X.X.X",
        "username": "USERNAME",
        "password": "PASSWORD"
    },
    "api": {
        "version": 1.1
    },
    "object_data": {
        "path": "PATH_OF_EXCEL_FILE"
    }
}
```

The file should be named ```settings.json``` and located under ```config/settings.json```

Any changes to the SMS credentials or path of the Excel file should be changed in the settings file.
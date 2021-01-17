Object Creation allows a user to create Checkpoint Network / Host objects and/or assign them to Object Groups that are defined in an Excel Spreadsheet.

For the script to work properly, a list of constraints need to be followed strictly.

## Running the script

Execute the ```main.py``` file in the corresponding project folder for the task that you want to run.

## Constraints

- An object/group name should not contain white spaces.
- If one row fails to process, the whole session is discarded and the error message will be provided to the user for he/she to fix it.
- When adding an object, leaving the ```Groups``` section empty will result in the creation of the object ONLY.
- If you want to add an object to a group, you will need to specify the group name in the group section.
- If you want to add the user to multiple groups, you will need to separate the group name with a ```;```.
- If a group is not already present on the firewall, the script will create it.

## File Format

An Excel sheet needs to be supplied with a list of the objects that needs to be extracted.

The format of the Excel sheet should be as followed:

![user_data_excel](https://github.com/mervin16/Checkpoint-Automation/blob/master/screenshots/object_creation_file_format.png)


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
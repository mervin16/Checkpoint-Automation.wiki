User Mobility allows a user to create Checkpoint User objects and/or assign them to User Groups that are defined in an Excel Spreadsheet.

For the script to work properly, a list of constraints need to be followed strictly.

## Running the script

Execute the ```main.py``` file in the corresponding project folder for the task that you want to run.

## Constraints

- A user / group name should not contain white spaces.
- When providing the email of the user, the script takes everything before the ```@``` to create the name of the user. Hence, each user created will have distinct names.
- Available ```Actions``` are ```add```, ```edit``` and ```delete``` ONLY. Any other arguments provided in the action section will stop the script.
- If one row fails to process, the whole session is discarded and the error message will be provided to the user for he/she to fix it.
- When adding a user, leaving the ```Groups``` section empty will result in the creation of the user ONLY.
- If you want to add the user to a group, you will need to specify the group name in the group section.
- If you want to add the user to multiple groups, you will need to separate the group name with a ```;```.
- The ```Action``` ```delete``` will remove the user completely whereas the action ```edit``` will remove users in specified groups.
- If a group is not already present on the firewall, the script will create it.

## File Format

An Excel sheet needs to be supplied with a list of the objects that needs to be extracted.

The format of the Excel sheet should be as followed:

![user_data_excel](https://github.com/mervin16/Checkpoint-Automation/blob/master/screenshots/user_creation_file_format.png)


## Settings File

A settings file should be supplied where information such as the SMS IP, the API version etc.. can be fetched within the script.

The settings file should be of JSON format and supplied as follows:

```
{
    "sms": {
        "host": "X.X.X.X",
        "username": "USERNAME",
        "password": "PASSWORD",
        "gateways": ["GATEWAY-NAME"],
        "policy": "POLICY-NAME"
    },
    "api": {
        "version": 1.1
    },
    "user_data": {
        "path": "PATH_OF_EXCEL_FILE"
    }
}
```

The file should be named ```settings.json``` and located under ```config/settings.json```

Any changes to the SMS credentials or path of the Excel file should be changed in the settings file.
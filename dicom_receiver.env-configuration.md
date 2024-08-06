`DELETE_SAVED_FILES=False` – If set to `False`, the files will be saved locally. If set to `True`, local files will be deleted as soon as they are uploaded to s3. 

`S3ARCHIVING=True` – If set to `True`, files will be uploaded to s3. If set to `False`, files will not be uploaded to s3. 

`SITE_DIR_DEFAULT='coins'` – If there isn't a site directory associated with the scanner in the database, this value will be used. 

`DEVICE_DIR_DEFAULT='prisma'` – If there isn't a device directory associated with the scanner in the database, this value will be used. 

`FILENAME_CONVENTION=MR` – If set to `SOP` the file name will be saved as the SOPInstanceUID (e.g., 1.2.840.113619.2.495.11554579.117579.25149.1646681242.68.dcm). If set to `MR` the file name will be saved in this format: SerieMR-SeriesNumber-InstanceNumber-EchoNumber.dcm (e.g., SerieMR-0003-0001-1.dcm).

`DICOM_SERVER_PORT=5000` – change to unused port locally, if needed

`SPECIAL_CHARS_TO_REPLACE` - add a list of special characters that are in the series label that should be replaced in double quotes, (e.g., " !([]{};?@#$%^&*+-/\|,><"). These special characters will be replaced by a single underscore in the series label.
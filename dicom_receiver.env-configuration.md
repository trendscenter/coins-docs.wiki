`DELETE_SAVED_FILES=False` – If set to `False`, the data will be saved locally. If set to `True`, local files will be deleted as soon as they are uploaded to s3. 

`S3ARCHIVING=True` – If set to `True`, image files will be uploaded to s3. If set to `False`, files will not be uploaded to s3. 

`SITE_DIR_DEFAULT='coins'` – If there isn't a site directory associated with the scanner in the database, this value will be used. 

`DEVICE_DIR_DEFAULT='prisma'` – If there isn't a device directory associated with the scanner in the database, this value will be used. 

`FILENAME_CONVENTION=MR` – Use SOP if you want to save filename as SOPInstanceUID. Use MR if you want to save filename as SerieMR-<SeriesNumber>-<InstanceNumber>-<EchoNumbers>.dcm.

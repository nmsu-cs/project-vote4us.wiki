# **System Design**

![image](https://private-user-images.githubusercontent.com/123403359/327315517-dfa4ed39-5065-4a90-907b-7f0a4db1bb90.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTQ2MjY0NTIsIm5iZiI6MTcxNDYyNjE1MiwicGF0aCI6Ii8xMjM0MDMzNTkvMzI3MzE1NTE3LWRmYTRlZDM5LTUwNjUtNGE5MC05MDdiLTdmMGE0ZGIxYmI5MC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNTAyJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDUwMlQwNTAyMzJaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jM2I1ZjNlYWQ2NGY1MmEyOTk5MDkzMWQ0NDRkYzc3ZDJhZTBiMjdlYWE5ZDBlYzk1MWVkYTRiNTEyMzg4ZjlmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.JJGn4zbCPcKyEjdXiFDWDTOuaEdOUUZ2P-50wZ5oio8)


***


## **System Design Discussion:**

We start by running the batch file to run the pip installs and store all the installations in the .venv file. This will then allow us to run RunModels.py and SetupML.py. Running the SetupML.py file will create the .yaml file, allowing us to train a model. That model is then used in waldoModel.py, which contains all our actual functions that output what we want, like image and video detection. RunModels.py will use those functions in conjunction with the GUI, which will be the project's final form.


***
**[home](https://github.com/nmsu-cs/project-vote4us/wiki)**
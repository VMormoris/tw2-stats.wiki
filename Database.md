
## World's ER Diagram

![WorldER](images/WorldER.drawio.png)

## General Idea

For each world you want to monitor a database that contains the above tables must exist. Each database also contains some triggers in order to automate the proccess of updating changes on history tables whenever changes on the corresponding "simple" table are detected.

*For setup information please visit the [setup-guide](Setup-Guide.md).*
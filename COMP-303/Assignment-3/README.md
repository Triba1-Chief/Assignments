# COMP 303 · CSV processing

This Java exercise builds lists of column names, writes them to CSV files and reads them back. The [data folder](data/) contains the three expected headers, with no student records.

## Run in a scratch directory

Start in this assignment folder with a JDK on your path. Tested with JDK 20. Choose a fresh output directory because the writer replaces files with matching names in the working directory.

```sh
mkdir csv-run
javac -d csv-run src/*.java
cd csv-run
java Program
```

The first three examples write and read students.csv, schedule.csv and exam.csv. Compare the results with the corresponding files in ../data/. The final example passes three null custom fields for studentZ. The resulting validation message is expected.

## Design

CsvProcess defines the processing sequence and closes the library state in a finally block. CsvReader and CsvWriter implement the individual operations. CsvFieldBuilder supplies student, schedule or custom columns, and CsvLibrary tracks the active file.

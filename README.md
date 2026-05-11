## Database Theory Project

As part of the modules taught as a Masters student.
I was tasked with the following assignment;

Decompose dataset into 3NF

The assignment contains a downloadable data set obtained from Kaggle (https://www.kaggle.com) in the "health data" portion of public data sets.
The dataset is called Big City Health.  
It contains many fields that are compound fields (items munged together) when they are in fact separate (a violation of the Relational Model and Codd's Rules).
Your assignment is twofold:

A. decompose the data into separate tables that conform to 3NF and insert the data into SQLite tables in a schema that includes foreign key constraints (see: https://sqlite.org/foreignkeys.html) as well as domain constraints on appropriate fields. Decide on the appropriate ON DELETE and ON UPDATE actions.
You should create the entire schema and insert the data using R with the RSQLite package.


Provide me with the Quarto or Rmarkdown file that:


    reads in the data
    decomposes the compound keys
    connects to a SQLite database
    creates the appropriate schema and tables (DDL) including foreign key constraints and domain constraints on fields where appropriate
    loads the data into the schema
    performs several joins such that each table is used at least once returning several lines from each join

B. You must also create an Entity Relationship diagram representing the final database. This can be done using Draw.io or another tool of your choice.

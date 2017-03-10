# v.1.0.1

## Pre-requisites

### HPCC Server
HPCC WsSQL (https://hpccsystems.com/download/free-modules/WSSQL/)

To test if your server has it installed, go to `http://<ip_address>:8510`

### Client
    install.packages("devtools")
    install.packages("RCurl")
    install.packages("XML")

## Get the latest package

    library("devtools")
    devtools::install_github("chuajoey/r2hpcc", ref="v1.0.1")

## Usage

    # Load package
    library(r2hpcc)
    # Create connection
    conn <- r2hpcc.Connect("<ip_address>","thor", "<username>", "<password>", 10)
    # Test connection
    r2hpcc.Echo(conn,"Hello!")

## Queries 

In these examples, "updatedperson" is a table name.

For information on supported SQL queries, see the HPCC WsSQL User Guide in https://hpccsystems.com/download/free-modules/WSSQL

### Simple queries

    resp <- r2hpcc.ExecuteSQL(conn, "select city, count(*) from updatedperson group by city") 
    resp1 <- r2hpcc.ExecuteSQL(conn, "select city, count(*) from updatedperson group by city", .Machine$integer.max)

    resp <- r2hpcc.ExecuteSQL(conn, "select * from updatedperson where city in ('TOPEKA', 'BRONSON')", 50)

    resp <- r2hpcc.ExecuteSQL(conn, "select * from updatedperson where (city = 'TOPEKA' or city = 'BRONSON')", 50)

### Parameterised queries

    resp <- r2hpcc.PrepareSQL(conn, "select * from updatedperson where city = ? and zip = ?",1000)
    mylist <- list()
    mylist[["city"]] <- "BRONSON"
    mylist[["zip"]] <- "66716"
    resp2 <- r2hpcc.ExecutePreparedSQL(conn, resp["Wuid"][1,1], mylist)
    resp2

## To-do's

* Push R data frames into new datasets in HPCC
* Token-based authentication (rather than exposing usernames and passwords in R code)
* Some of the functions still return JSON strings - need to be converted to R objects

## Additional packages

Note that although the queries are done in HPCC, further calculations are still done in R. To take full advantage of HPCC-ECL's capabilities, vector calculations and data manipulations are best done on the HPCC server.  Use the [rHpcc](https://github.com/hpcc-systems/HPCC-R) package.

If you want to embed your R code in HPCC-ECL, see the [ECL EMBED](https://hpccsystems.com/download/documentation/ecl-language-reference/html/EMBED_Structure.html) structure.

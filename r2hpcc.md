# v.1.0.1

## Pre-requisites

### HPCC Server
HPCC WsSQL (downloaded link https://hpccsystems.com/download/free-modules/WSSQL/)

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

### Simple queries

    resp <- r2hpcc.ExecuteSQL(conn, "select city, count(*) from updatedperson group by city") 
    resp1 <- r2hpcc.ExecuteSQL(conn, "select city, count(*) from updatedperson group by city", .Machine$integer.max)

    resp <- r2hpcc.ExecuteSQL(conn, "select * from updatedperson where city in ('TOPEKA', 'BRONSON')", 50)

    resp <- r2hpcc.ExecuteSQL(conn, "select * from updatedperson where (city = 'TOPEKA' or cit = 'BRONSON')", 50)

### Parameterised queries

    resp <- r2hpcc.PrepareSQL(conn, "select * from updatedperson where city = ? and zip = ?",1000)
    mylist <- list()
    mylist[["city"]] <- "BRONSON"
    mylist[["zip"]] <- "66716"
    resp2 <- r2hpcc.ExecutePreparedSQL(conn, resp["Wuid"][1,1], mylist)
    resp2

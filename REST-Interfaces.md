# Interfaces

## CSV


HTTP GET `/api/v1/csv/data`



HTTP POST `/api/v1/csv/upload`

Parameters:

    {
      file: file
      fileName: file.name
    }



## Oracle

HTTP POST `/api/v1/oracle`

data

    {
      table: {
        name: table,
        tag: tableTag or table
    }
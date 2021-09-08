# Troubleshooting

- *The server principal \<login> is not able to access the database \<database> under the current security context.*

    This can occur when a Measure View access another database. The precise cause is not understood, but may have something to do with Dynamic SQL execution. A fix is to slightly reduce a level of security using the . This must be applied to the database that hosts TDQ and the database included in the Measure Query:

    ```
    ALTER DATABASE <TDQ host database> SET TRUSTWORTHY ON;
    ALTER DATABASE <other database> SET TRUSTWORTHY ON;
    ```
#Server configuration variables for thecity.sfsu.edu

1. ssh `username@thecity.sfsu.edu`
2. Write your credentials
3. Upload `.jar` files using [FileZilla](https://filezilla-project.org/) or any `FTP` client.
4. Run the jar file using `java -jar jar_name.jar`

# Troubleshooting

## Connection refused error

1. If your client does not connect properly with the server hosted in thecity, your client's port configuration variables must be aligned with the server's port configuration variables.  

For instance, the general ports we have are currently:

* `lobby`: `9255`
* `cow`: `20038`
* `rno`: `20039`
* `sdv`: `20040`

It might change in the future, feel free to contact the server team to see which ports are currently active on `thecity.sfsu.edu`

2. It may help if you run the code `ps aux | grep java` and it will display all the `java` processes that are running, which includes the `java` servers that are running in `thecity.sfsu.edu`
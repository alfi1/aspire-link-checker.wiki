## Instructions for using aspire_link_check_mis_jdbc.py

## Install the driver
Install the JDBC driver, from the [instructions in the project wiki ](https://github.com/alfi1/aspire-link-checker/wiki/Installing-a-JDBC-driver-on-Linux).

## Run the script
You will need `git`, `python3`, and `pipenv` installed on your Windows machine. 

1. Clone this repository to your machine.
2. Setup the pipenv environment - this will install and keep all packages for this script separate from anything else you are running in python.

   ```bash
   pipenv install
   ```
   
3. Then enter the pipenv shell to actually run your code.

   ```bash
   pipenv shell
   ```

4. Now assuming you have setup your config file (see below) you are ready to go

   ```bash
   python aspire_link_check_mis_jdbc.py
   ```

## Getting configured

There is a file called `config-template.yml` copy this to a new file called `config.yml` and update it with your 
specific user details.

The default configuration looks like this: You can change the SQL query here if you need to. 
Note that the default sql query includes a `LIMIT` clause so that you can try it out before you run it for real.

```yml
database:
  host: tenant-advancedmis.talis.com
  database: yourdatabasename
  username: yourusername
  password: yourpassword
sql: |
  -- the current time period for lists that have links you want to check
  -- this will be the value as you find it in the time period column of the all list items report
  SELECT
    i.item_url,
    l.title,
    i.web_address
  FROM
    f_rl_items i,
    f_rl_lists l
  WHERE i.list_guid = l.list_guid
  AND i.status = 'Published'
  AND i.web_address != ''
  AND i.time_period = '21/22'
  LIMIT 2
```
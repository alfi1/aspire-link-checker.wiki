In order to connect to the Aspire Advanced MIS using Linux, you will need to install the Redshift diver.

This is what I did on 29/06/2021:

Download Redshift driver for Linux from: https://www.progress.com/odbc/amazon-redshift

At the Linux prompt:

/mnt/c/Users/alfi1/Downloads/PROGRESS_DATADIRECT_ODBC_REDSHIFT_LINUX_64.tgz

cd

/mnt/c/Users/alfi1/Downloads/PROGRESS_DATADIRECT_ODBC_REDSHIFT_LINUX_64.tgz

tar -xvf PROGRESS_DATADIRECT_ODBC_REDSHIFT_LINUX_64.tgz

./ PROGRESS_DATADIRECT_ODBC_8.0_LINUX_64_INSTALL.bin

cd Progress/DataDirect/ODBC_80_64bit

cd /

LD_LIBRARY_PATH=/home/alfi1/Progress/DataDirect/ODBC_80_64bit/lib:/home/alfi1/Progress/DataDirect/ODBC_80_64bit$JRE_PATH ; export LD_LIBRARY_PATH

ODBCINI=/home/alfi1/Progress/DataDirect/ODBC_80_64bit/odbc.ini ; export ODBCINI

ODBCINST=/home/alfi1/Progress/DataDirect/ODBC_80_64bit/odbcinst.ini; export ODBCINST

sudo apt-get install python3-dev

sudo apt-get install unixodbc unixodbc-dev

sudo cp /home/alfi1/Progress/DataDirect/ODBC_80_64bit/odbc.ini /etc/.


# User Guide
To help you set up our bank app, please follow this user guide.

**Part One: Installing the proper software.**

Before using our program, you need the following software:
- MySQL Server
- MySQL Workbench
- MySQL Connector/J
- Java Development Kit (Version 8, Update 51)
- Eclipse (Luna or Mars Versions)

To get the MySQL software, you may download the installer for these products here:
[http://dev.mysql.com/downloads/installer/](http://dev.mysql.com/downloads/installer/)
Please download the bigger file to ensure that you can install the necessary software MySQL. Please refer to this link for installing the MySQL Community Server: [https://dev.mysql.com/doc/refman/5.0/en/installing-cs-overview.html](https://dev.mysql.com/doc/refman/5.0/en/installing-cs-overview.html)

You can download the Java Development Kit from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). Please be sure to accept the license agreement and download the one that is compatible for your operating system.

Eclipse (Mars Version) can be downloaded [here](https://www.eclipse.org/downloads/). Please be sure to download the version that is compatible for your operating system.

**Part Two: Importing the necessary files for the program.**

At this point, we need to import the program files into Eclipse so that it can be used.

1. Open up Eclipse.
1. On the top left of the window, click File > Import.
1. In the import window, click the Git folder, then Project from Git, then Next.
1. After that, Click Clone URL and press Next.
1. Copy this : https://github.com/UHrocks7/AnonymousBankApp.git and paste it on the URl field.
1. Enter your github account and click Next.
1. Once transfer is finish click Finish.

Now you have imported the java files of our project. Just change the sql fields to your own sql account info.

**Part Three: Setting up the SQL**
1. name the query teamanon.
1. In that query, create a two tables. name the two tables user and bank_statement.
1. On the user table, add 5 columns and name them iduser, name, password, email, birthdate, status respectively.
1. On the bank_statement table, add 3 columns and name them  userid, checking, savings respectively.

SQL set up done.

Using Eclipse, you can run the program.
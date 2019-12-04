In TADDM, many attributes values are stored as enumeration values, so that the attribute value is a numeric digit rather than a descriptive text.

When creating reports from the TADDM data, it is – currently – only possible to present the user with meaningful information by hardcoding enumeration translations in the report, or the queries that generate the data for the report.

To make such enumeration translation more flexible, the enums\_view script has been developed.

The enums\_view script reads all TADDM enumerations from the platform-model.jar file, and creates and executes sql scripts to maintain the enumeration specifications in a database table and a view. This allows you to retrieve the actual enumeration value from report queries by simple joins between the enumerated value and the table or view created by the enums\_view script.

Usage example
-------------

The CIRole attribute of a ComputerSystem is an example of one such enumerated attributes. Without translation, the CIRole is represented as a numeric value – as demonstrated below:

    select displayName_C, CIRole_C from BB_COMPUTERSYSTEM40_V  
    where cirole_c is not null fetch first 3 rows only  
      
    DISPLAYNAME_C                  CIROLE_C  
    ------------------------------ --------  
    NC041130.kraklab.pl.ibm.com           3  
    NC041043.kraklab.pl.ibm.com           3  
    ibmsccd751demo.tivoli.edu             3

By joining the results with the view created by the enums\_view script, the real value of the enumerated attribute is returned:

    select displayName_C, FIELD_NAME_C from BB_COMPUTERSYSTEM40_V as c  
    join BB_ENUMERATIONS_V as e on e.FIELD_VALUE_C = c.CIROLE_C and e.enumeration_name_c = 'CIRoleEnum'  
    where cirole_c is not null fetch first 3 rows only  
      
    DISPLAYNAME_C               FIELD_NAME_C  
    --------------------------- ------------  
    NC041130.kraklab.pl.ibm.com TEST  
    NC041043.kraklab.pl.ibm.com TEST  
    ibmsccd751demo.tivoli.edu   TEST

Tables and views
----------------

The enums\_view script creates following objects in the TADDM database:

Table:  ENUMERATIONS

|Column name|type|Description|
|---|---|---|
|ENUMERATION\_NAME\_X|varchar(192)|Name of the enumeration|
|FIELD\_NAME\_X|varchar(192)|Name of the enumeration field|
|FIELD\_TYPE\_X|varchar(16)|Type of enumeration value|
|FIELD\_VALUE\_X|integer|Enumeration value|

View:   BB\_ENUMERATIONS\_V

|Column name|Description|
|---|---|
|ENUMERATION\_NAME\_C|Name of the enumeration|
|FIELD\_NAME\_C|Name of the enumeration field|
|FIELD\_TYPE\_C|Type of enumeration value|
|FIELD\_VALUE\_C|Enumeration value|

Installation
------------

To minimize the risk of removing the script inadvertently as part of an upgrade, copy the associated files, enums\_view.py  and enums\_view.bat to a location on your TADDM storage server which is not part of the standard TADDM directory structure. It is recommended that you use a two-level subdirectory structure – for example  $COLLATION\_HOME/custom/bin – to use a directory structure that is similar to the directory structure TADDM uses for support and sdk tools.

All directories and files you create should be owned by the TADDM instance user.

Depending on the chosen location for the scripts, you may have to modify the first line to correctly launch the TADDM environment from the script.

The first line in each eunms\_view script should point to the jython\_coll\_253 script in the $COLLATION\_HOME/bin directory. Use the relative location of the directory to initialize the environment.

If for example, the enums\_view scripts are located in $COLLATION\_HOME/cust/bin use the following path to launch the jython interpreter and initiate the TADDM environment:

Linux: ../../dist/bin/jython\_coll\_253  

Windows: ..\\..\\dist\\bin\\jython\_coll\_253.bat

If the script enums\_view scripts are located in $COLLATION\_HOME/bin use the following path to launch the jython interpreter and initiate the TADDM environment:

Linux: ./jython\_coll\_253  

Windows: .\\jython\_coll\_253.bat

Invocation
----------

To launch the enums\_view script simply execute the script. If no arguments are provided, the help information is displayed.

The invocation syntax is:

    enums_view.py <action> [-u|-user <username>] [-p|--password <password>] [-q|--quiet] [-h|--help]
    
    <action> action to perform. Valid actions are:
      scripts Creates sql scripts to create the database objects.
      create  Executes the create_enums_view_table.sql script
      remove  Executes the drop_enums_view_table.sql script
      help    Show this help informaiton
    
    -u, --user <user>           User to perform the action as. Default value is 'administrator'
    -p, --password <password>   Password that authenticates this user. Default value is 'collation'
    -q, --quiet                 Suppress output to the console
    -h, --help                  Displays this help message.

The sql sripts created by using the ‘scripts’ action are stored as create\_enumeration\_table.sql and drop\_enumeration\_table.sql in $COLLATION\_HOME/etc/views.

Messages from this script are logged in $COLLATION\_HOME/log/enums\_view.log.

The enums\_view script leverages the TADDM dbupdate script to perform database operations. For that reason, the TADDM storage server must be operational when the enums\_view script is invoked with the ‘create’ or ‘remove’ actions.

Examples
--------

To create sql scripts that can be used to create the enumeration database objects, use the 'scripts' option

    enums_view.py scripts

To create the enumeration database objects, use the 'create' action after the scripts have been created

    enums_view.py create

To drop the enumeration database objects, use the 'remove' action after the scripts have been created

    enums_view.py remove

To use specific set of credentials to log on to TADDM use the -u and -p options

    enums_view.py <action> -u <your-user> -p <your-password>

Downloads
---------

Click to download:  

Main script:         [enums_view.py](../raw/master/enums_view.py)

Windows launcher:    [enums_view.bat](../raw/master/enums_view.bat)

Documentation:       [User's Guide](../raw/master/enums_view.pdf)
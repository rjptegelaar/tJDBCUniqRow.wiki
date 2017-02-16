Before you do anything in Talend, you will need a database. It doesn't really matter what kind of database as long as it has decent JDBC support and it supports unique constraints. Next we need a table, by default the component will use a table called ‘idempotent’, but you can change it if you want. The table needs at least one column which has a unique constraint on it, by default it uses a column named ‘id’, but you can change it if you want. It is very important that the column has a [unique constraint](https://www.w3schools.com/sql/sql_unique.asp), the component won’t work otherwise. I use the following create script for testing, it will probably work for most databases. If not, you can always tweak it a little.

    create table idempotent(id varchar(255) not null unique);

If you have your database in place and the table is created, you can get started in the Talend Studio:

1. Import the component into your Talend Data Integration Open Studio ([See Talend help on the subject](https://help.talend.com/display/KB/Installing+a+custom+component) or just copy the entire zip into the plugins/org.talend.designer.components.localprovider directory).
2. Add a tJDBCConnection to the canvas. If you have never used the component before, just look at the Talend documentation, it is pretty well documented and a lot of people use it.
3. I would strongly suggest enabling the autocommit option on the tJDBCConnection, this will make your life a lot easier. You can do a manual commit using the tJDBCCommit, but I tend to forget, so I usually just use autocommit. It is in the advanced tab of the component, if you can’t find it just check the Talend documentation.
4. Now add a tJDBCUniqRow component to the canvas and place it in your job. The job will just copy your schema and data.
5. Select the tJDBCConnection from the component list.
6. Select a column you want to use to filter on.
7. You have two outputs, Uniques and Duplicates. Uniques are unique rows, Duplicates are all the rows that have already been processed.
8. Put whatever logic you want behind it. 
9. Don’t forget to propogate your schema and you are ready to run your job!


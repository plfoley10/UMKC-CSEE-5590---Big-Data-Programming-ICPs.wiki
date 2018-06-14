In this ICP HBase commands were generated but not tested.

First, to open up the HBase shell the following command was used:

hbase shell

To generate a table the follow was used:

create 'table name', 'column family name1', 'column family name2'

To insert elements into a table, the put command is used along with indicating where the element should be placed. For example:

put 'table name', 'row number', 'column family name1: column name', 'element to be inserted'

There are other types of commands as well: General, Table Management, Data Management, and HBase Surgery Tools.

The General Commands used and their explanations are the following:

status
Show cluster status

status 'simple'
Show simple explanation of cluster status.

status 'summary'
Show summary of cluster status.

status 'detailed'
Show detailed explanation of cluster status.

version
Show the HBase version being used.

whoami
Show the current user.

The Table Management Commands used and their explanations are the following:

alter 'table name', 'addition column family name'
The alter commands allows the user to add information to the table. In the above example a column family is added.

describe 'table name'
Outputs the description of the table.

list
Outputs the names of all tables.

The Data Management Commands used and their explanations are the following:

delete 'table name', 'row number', 'column name'
Delete a specific element from the table.

get 'table name', 'row number', 'column name'
Get the value from a specific location in a table.

The HBase Surgery Tools Commands used and their explanations are the following:

balancer
Triggers the cluster balancer.

balance_switch true
Enable balancer.

balance_switch false
Disable balancer.

split 'table name'
Split a table.



MySQL5.5后默认存储引擎都是innodb。一般生产数据库重启之后，都需要进行预热，加载数据到innodb_buffer_pool业务正常的对数据读取会加热数据，但这个过程很漫长且影响服务，那重启mysql之后我们该怎么人工预热呢？
对于MyISAM表，表的统计信息都是现成的，无需人工预热。
但InnoDB的存储格式和MyISAM不一样, innodb会在mysql启动后的第一次访问表的时候,统计表的索引基数等相关信息,如果表很多的话,这是一个巨大的开销。所以在正式提供服务之前,就把表打开,放入到innodb buffer pool中。 默认情况，只有某条数据被读取一次，才会缓存在innodb_buffer_pool。所以，数据库刚刚启动，需要进行数据预热，将磁盘上所有数据缓存到内存中，数据预热可以提高读取神速。

对于mysql5.0版本，方法比较简单，执行下面sql：

  `SELECT COUNT(*) FROM INFORMATION_SCHEMA.TABLES;`

对于mysql5.1版本，执行下面sql，并执行该sql的结果来进行预热：

 `SELECT concat('select * from ',table_schema,'.',table_name,' limit 1;') FROM information_schema.tables where engine='innodb';`

对于Innodb 数据库，可以通过系统表信息，进行数据预热:


> SELECT DISTINCT CONCAT('SELECT ',AB.ndxcollist,' FROM ',AB.db,'.',AB.tb, ' ORDER BY ',AB.ndxcollist,';') AS SelectQueryToLoadCache
> FROM 
>     (SELECT AA.engine,
>          AA.table_schema AS db,
>          AA.table_name AS tb,
>          AA.index_name,
>          GROUP_CONCAT(AA.column_name
>     ORDER BY  AA.seq_in_index) AS ndxcollist
>     FROM 
>         (SELECT B.engine,
>         A.table_schema,
>         A.table_name,
>          A.index_name,
>         A.column_name,
>         A.seq_in_index
>         FROM information_schema.statistics A , 
>             (SELECT engine,
>         table_schema,
>         table_name
>             FROM information_schema.tables
>             WHERE engine='InnoDB' ) B
>             WHERE B.table_schema NOT IN ('information_schema','mysql')
>                     AND A.table_schema = B.table_schema
>                     AND A.table_name = B.table_name
>             ORDER BY  A.table_schema,A.table_name,A.index_name,A.seq_in_index ) AA
>             GROUP BY  AA.table_schema,AA.table_name,AA.index_name ) AB
>         ORDER BY  AB.db,AB.tb




导出对应的SQL文件，然后启动后加载执行。



人为SQL预热

1. 加载主键索引

select count(*) from tbl where no_index_col=0;

2. 加载非主键索引

select count(*) from tbl where index_col like “%0%”;

3. 加载BLOB/TEXT列

select count(*) from tbl where blob_col like “%0%”；

4. 分段加载大表数据

select count(*) from tbl where id between 1 and 10000000 and no_index_col=0;
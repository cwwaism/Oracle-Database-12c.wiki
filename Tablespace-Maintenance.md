# Increase Tablespace Size

Script to add space by adding 10 datafiles each 8G to a tablespace that stores data in ASM:

	DECLARE
	  tbs_size_stmt VARCHAR2(100);
	BEGIN
	  tbs_size_stmt:='ALTER TABLESPACE tablespace_name ADD DATAFILE SIZE 8G AUTOEXTEND OFF';
	FOR tblspc IN 1..10
	loop
	   EXECUTE IMMEDIATE tbs_size_stmt;
	  dbms_output.put_line(tbs_size_stmt);
	END loop;
	END;
	/
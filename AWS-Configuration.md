
## Databases

JDA uses MySQL on [AWS RDS](https://aws.amazon.com/rds/).  The prod and dev servers each have their own RDS instance.  The production RDS server is named jda02-data.  The dev RDS is named zeegajda.  

Access to at least the prod server limited by Amazon's firewall.  If you need to connect to the prod database to run a SQL command or with MySQL Workbench, you have to change the firewall security settings via web-based console.  Just edit the default security group and add your IP address (it is the default value under "Add").  

One can dump the database with MySQL Workbench.  First, change the security group and then, for production, connect to jda02-data.c6qarw8l3hxk.us-east-1.rds.amazonaws.com.  
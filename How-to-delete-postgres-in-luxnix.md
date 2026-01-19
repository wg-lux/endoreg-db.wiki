❯ sudo su postgres            
[sudo] password for admin: 

[postgres@gc-02:/home/admin]$ cd ~

[postgres@gc-02:~]$ pwd
/var/lib/postgresql/16

[postgres@gc-02:~]$ exit#
exit#: command not found

[postgres@gc-02:~]$ exit
exit

~ took 20s 
❯ sudo rm -rf /var/lib/postgresql/16                      

~ 
❯ sudo systemctl restart postgresql.service  

~ took 5s 
❯ sudo systemctl restart lx-annotate-boot.service 

~ 
❯ sudo su postgres                               

[postgres@gc-02:/home/admin]$ cd ~

[postgres@gc-02:~]$ pwd
/var/lib/postgresql/16

[postgres@gc-02:~]$ ls
base    pg_commit_ts  pg_hba.conf    pg_logical    pg_notify    pg_serial     pg_stat      pg_subtrans  pg_twophase  PG_VERSION  pg_xact               postgresql.conf  postmaster.pid
global  pg_dynshmem   pg_ident.conf  pg_multixact  pg_replslot  pg_snapshots  pg_stat_tmp  pg_tblspc    pg_vectors   pg_wal      postgresql.auto.conf  postmaster.opts

[postgres@gc-02:~]$
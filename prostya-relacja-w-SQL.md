- one-to-many

```
create table USERS (
USERNAME varchar(15) not null primary key,
ADDRESS varchar(255) not null
);
create table BILLINGDETAILS (
ACCOUNT varchar(15) not null primary key,
BANKNAME varchar(255) not null,
USERNAME varchar(15) not null,
foreign key (USERNAME) references USERS
);
```

- many-to-many

```
create table USER_BILLINGDETAILS (
USER_ID bigint,
BILLINGDETAILS_ID bigint,
primary key (USER_ID, BILLINGDETAILS_ID),
foreign key (USER_ID) references USERS,
foreign key (BILLINGDETAILS_ID) references BILLINGDETAILS
);
```
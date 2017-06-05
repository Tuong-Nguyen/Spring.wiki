Mapping Model Class into Database Tables
We can map a model object into table with the help of @Entity annotation.

Setting relationship
There are three types of relationship degrees:
 - One to One (1:1) - "one employee works for one department" corresponds.
 - One to Many (1:N) or Many to One (N:1) - depending upon from which perspective we are looking at the relationship. "One employee works in many projects.
 - Many to Many (N:M) - "Many books are written by many authors."

As above, we have the following annotation:
 - @OneToOne.
 - @OneToMany.
 - @ManyToOne.
 - @ManyToMany.

Commitment control is a function that ensures data integrity. It defines and processes a group of changes to resources, such as database files or tables, as a transaction.

Commitment control either ensures that the entire group of individual changes occur on all systems that participate in the transaction, or ensures that none of the changes occur. IBM i uses the commitment control function to commit and rollback database transactions that are running with an isolation level other than *NONE (no commit).

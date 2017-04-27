Q : By what parameter Post are sorted?

A : If using manual sorting, then the plugin stores the sort index in a separate table on which a MySQL JOIN is added when querying this term's posts.

Q: I would like to display order id on my post, how could i do it? 

A: Order ID?  Can you elaborate please.  Are you referring to the order of that post within a given taxonomy term?  In which case there isn't any built-in functionality to do this, you'll need to get it from the a direct sql query on the custom table.
Alternatively you can wait for the next version of this plugin which will bring in such functionality.
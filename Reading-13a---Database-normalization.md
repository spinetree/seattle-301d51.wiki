Normalization is about slicing your data into buckets that make sense for how it's used.

Advantages:
- Reducing repetition 
- Make updating things less complicated
- Make queries simpler

Each table should be data about one thing. 

Each piece of data should be stored in the same place in every record.

Normalization standards (yusss)

First Normal Form – The information in a table with each column containing values. No repeating columns.

Second Normal Form – First normal form PLUS data in the columns is all dependent on the primary key - it all is stuff that changes if the primary key changes (an indication that this is a unique record)

Third Normal Form – Second normal PLUS data in the columns is all dependent on the primary key non-transitively - (don't fully understand this part)

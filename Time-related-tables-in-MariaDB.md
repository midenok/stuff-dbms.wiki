## Requirements definition
### Technical Report: [SQL Support for Time-Related Information](http://jtc1sc32.org/doc/N2401-2450/32N2439-text_for_ballot-PDTR_19075-2.pdf)

## Implementation draft
For now for simplicity reason let us leave beyond the scope of investigation any other types of versioning except for **system versioning**.
 
### System versioned tables
There are two possible approaches to implement system versioning:

1. **simple method** that was depicted by TR: the versioning is implemented as additional rows, records are timestamped by System time which becomes part of Primary key.
2. **complicated method** by implementing history records in separate History segment.

For now let us leave simple method for later examination and look more closely on complicated method.

### Open questions
What are the reasons to choose **method 2** over **method 1**?

#### Possible advantages of method 2:
1. Separate data segment for history brings possibility to organize data storage in historical manner where early data can be backed up and removed from working system.
2. Clustered index tree with **method 1** will be much larger: additional grow factor of time will be applied. This may be performance overkill.

### Method 2: System versioning with History segment
The following should be considered for implementation:

1. Additional *History segment* in tablespace for holding historical rows;
2. Additional property for Tables that will mark them as *system-versioned*;
3. System-versioned Tables receive automatically *System Timestamp field* and *History pointer* for newly created rows;
4. Transaction have additional *Prepare buffers* for preparing historical rows on transaction execution;
5. Upon Transaction execution for system-versioned Tables any first change to Row triggers *rollback extraction*: it should extract consistent row value like usual rollback process would do. This "rolled back" row is added to Prepare buffer as historical row. Changed Row receives History pointer pointing to historical row. Pointer to changed Row is remembered in *array of changed records*;
6. Upon Transaction commit for each Prepare buffer get array of changed records and update their System Timestamp field. Historical rows from Prepare buffer are copied to History segment;
7. Before History segment is flushed to disk, all corresponding REDO records are flushed to Redo log.
8. On historical SELECT for each found index record if Table is system-versioned and there is historical row and its System Timestamp is later or equal to SELECT timestamp then search history for least later version after SELECT timestamp. Otherwise ignore history and behave like usual Consistent Read.
9. Periodically there should be Clustered Index snapshots made to reflect complete state at certain points of time. This will provide more robustness and cleaner Cluster Index since early deleted rows will be left in snapshots.

## Conclusion
**Method 2** looks too complicated for first implementation. Moreover there is no solid justification for choosing it over **method 1**. Probably it would be more wise to start with **method 1** and in the process of implementation collect more knowledge related to **method 2**.


Data Modeling Tutorial
This is an introduction to data modeling using the Entity-Relationship (ER) approach. This tutorial should be read after you familiarize yourself with the basic concepts in relational databases (tables, records, fields) covered in the Hoffer textbook. The basic techniques described here are applicable to the development of relational databases based on systems such as MS SQL Server, Oracle, IBM DB2 and MySQL.

The pages on Data Modeling contained in this site were originally written by researchers at the Information Technology Services at The University of Texas at Austin.  The original writings have been edited for content, style, and graphical appearance by Stefano Grazioli and Mike Morris to adapt them to the specific needs of the MSMIT program.  Some sections are completely new.

What is a data model?
A data model is the design for a repository of information.  It is a tool to specify (1) the information that a business needs and (2) how that information is organized.  To use a common analogy, a data model is to a database system what an architect's building plans are to a building.

A few characteristics of data models are worth noting:

Data models are typically independent of any specific hardware or software.
A data model is user-centered. Rather than try to represent the data as a database would see it, the data model focuses on representing the data as the user understands it.
A data model is a specification of the informational needs of a business.  It serves as a bridge between the things that make up the real-world, and the physical representation of those things in a database.
Why is Data Modeling Important?
Data modeling is probably the most labor intensive and time consuming part of the development of any database system. Why bother, especially if you are pressed for time? A common response by practitioners is that building a database without a model is akin to building an airplane without blueprints: in either case, it is not likely to fly.

The goal of the data model is to make sure that the all the information required by a business is accurately represented. Because the data model uses widely understood notations, it can be reviewed and verified as correct by analysts and end-users.

The data model is detailed enough to be used by database developers as a "blueprint" for building an actual ("physical") database. The information contained in the data model will be used to define the relational tables, the primary and foreign keys, stored procedures, and the triggers.

A poorly designed database will require more maintenance than a well-designed one. Without careful modeling, you may create a database that omits data required to create critical reports, produces results that are incorrect or inconsistent, or is unable to accommodate changes in the user's requirements.

As a caveat, remember that data modeling is only half of any system design process, the other half being the process modeling (which is not covered in this tutorial). The data model focuses on what data should be stored in the database while the process model deals with how the data is processed. To put this in the context of the development of a relational database, the data model is used to design the relational tables, while the process model is used to design the queries which will access and perform operations on those tables, as well as the programs that compose the overall system that is being developed.

Outcomes of Data Modeling
The development of information system is typically decomposed in five steps:

Planning and analysis / requirement determination
Conceptual design
Logical design
Physical design
Implementation.
These step do not necessarily occur in a neat orderly sequence as their sequential numbering might suggest, however they are a good starting point to understand what is going on.  Data modeling activities take place mostly in step 2, 3 and 4.

The data modeler gets its inputs from the planning and analysis stage. In this stage the modeler, along with analysts, collects information about the requirements of the database by reviewing existing documentation and interviewing end-users.

In steps 2, 3 and 4 the data modeler produces four key deliverables:

A conceptual data model - this is a high-level description of a business informational needs.  It typically includes only the main concepts and the main relationship among them.  Typically this is a first-cut model, with insufficient detail to build an actual database.
A logical data model - this is a more detailed specification of a business informational needs.  When we write or say "data model" we usually mean "logical data model."
A data dictionary  - This is a document that describes in detail the data, relationships, and rules required by the database. The dictionary provides the detail required by the database developer to construct the physical database. For example, a data dictionary would include information on what kind of user id we are using for our customers (how long is it? is it a number? alphanumeric? etc..), as well as a definition of what exactly a "customer" is.  Finding good definitions sometimes proves trickier than one may imagine.
A physical data model - this is a more technically oriented document that adds on the logical data model information about how the database will be actually built, i.e. its physical implementation.
ER modeling is a type of Data Modeling
There are two major methodologies used to create a data model: the Entity-Relationship (ER) approach and the Object Model approach. This tutorial describes the Entity-Relationship approach.

Entity-Relationship (ER) modeling was originally proposed by Peter and formalized by Chen in 1976. Simply stated, an ER modeler views the real world as made of entities and relationships. These entities and relationships are represented by means of Entity-Relationship Diagrams (ERD).

The key artifact in the ER approach is the Entity-Relationship Diagram, or ERD - either logical or physical.  An ERD is a specific type of pictorial to represent data and their organization (examples below). Because the diagram is often easier to understand than alternative methods to describe information needs, the ERD is a valuable tool to communicate with the end-user.  For the database designer, the utility of the ERD is that it maps well to the relational model, so that the constructs used in the ERD can easily be transformed into relational tables, i.e. a working database.

Summary
A data model is a plan for building a database. To be effective, it must be simple enough to express the end user informational needs, yet detailed enough for the developers to create a physical database.

The Entity-Relation (ER) approach is the most common method used to build logical and physical data models for relational databases.

 (C) McIntire School of Commerce at the University of Virginia
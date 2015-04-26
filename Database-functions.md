The description of all data is organized by experiment, datatype and acquition computer. For access via the gui check out the main manual. In these section mainly the matlab functions interacting with the data are described.

To **load a database**, use

    [db,filename] = load_testdb(datatype, hostname);

where `datatype` is one of the 4 main datatypes with different record structures:
* 'ec' - electrophysiology
* 'tp' - two-photon and regular microscopy 
* 'wc' - webcam data
* 'oi' - intrinsic signal, flavoprotein and gcamp wide field imaging

and `hostname` is one of the acquistion computers, e.g. jander, daneel or wall-e. 
Loading a database with `load_testdb` does not lock a database, and ignores an existing file lock.

Save **save a database**, use

    [filename,lockfile] = save_db(db, filename, suggest, lockfile)














Graphs of groups of experimental data can be made through the gui by calling 
    
    graph_db

when the button [Compute] is clicked, the gui-specific function `graphdb_compute` is called. This calls in turn

    [r,p,filename,h] = groupgraph(groups,measures,varargin)

   
## Introduction

TownManager is probably the most important class in MCTowns. It provides API for performing CRUD (Create, Read, Update, Delete) operations on towns, territories, and regions.

## Reference API

You should peruse TownManager's documentation [here.](http://jmhertlein.net:4555/~joshua/jd/MCTowns/net/jmhertlein/mctowns/database/TownManager.html)

## 'Get' Operations

### Getting a Reference to the TownManager

    TownManager manager = MCTowns.getTownManager();

This method must only be called after MCTowns' onEnable method has run.

### Getting a Town Object

Simply call [TownManager::getTown(String)](http://jmhertlein.net:4555/~joshua/jd/MCTowns/net/jmhertlein/mctowns/database/TownManager.html#getTown(java.lang.String\)).

Example:

    Town t = manager.getTown("Skingrad");

### Getting a Territory Object

Call [TownManager::getTerritory()](http://jmhertlein.net:4555/~joshua/jd/MCTowns/net/jmhertlein/mctowns/database/TownManager.html#getTerritory(java.lang.String\)).

Example:

    Territory t = manager.getTerritory("skingrad_territ_main");

or, to get all Territories in a Town, for instance...

    Town t = ...
    List<Territory> territs = new LinkedList<>();
    for(String territName : t.getTerritoriesCollection())
        territs.add(manager.getTerritory(territName));

### Getting a Plot Object

Call [TownManager::getPlot()](http://jmhertlein.net:4555/~joshua/jd/MCTowns/net/jmhertlein/mctowns/database/TownManager.html#getPlot(java.lang.String\)).

Example:

    Plot p = manager.getPlot("skingrad_plot_plot1");

or, to get all Plots in a Territory, for instance...

    Territory t = ...
    List<Plot> plotss = new LinkedList<>();
    for(String plotName : t.getPlotsCollection())
        plots.add(manager.getPlot(plotName));

### Creating New Regions and Towns

## Creating New Towns

TODO...
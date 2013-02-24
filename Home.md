#_GHTorrent_

Welcome to the _GHTorrent_ project, an effort to bring Github's data to the hands of the software engineering research community, without taxing Github. 

GHTorrent reads GitHub events from the [Github Events stream](https://api.github.com/events), stores them to a 
MongoDB database, retrieves the linked data, extracts them to a relational format and provides them in MongoDB and MySQL dump format over Bittorrent.

* See a list of [Available Torrents](http://www.ghtorrent.org/downloads.html)
* [[Retrieving the data]]
* [[Setting up a Mirroring Cluster]]

All original data is copyright of its owners. 

The GHTorrent project is brought to you by the [SENSE](http://istlab.dmst.aueb.gr/content/groups/g_sense-details.html) group at the [Athens University of Economics and Business](http://www.aueb.gr) and
the [SERG](http://swerl.tudelft.nl/bin/view/Main/WebHome) group at the [Technical University of Delft](http://www.tudelft.nl).

If you use the dataset or the provided tools for research, please provide a reference to the following work:

> Georgios Gousios and Diomidis Spinellis, "GHTorrent: GitHub’s data from a firehose," in _MSR '12: Proceedings of the 9th Working Conference on Mining Software Repositories_, June 2–3, 2012. Zurich, Switzerland.
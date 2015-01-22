Welcome to the hmda-viz-prototype wiki!

# HMDA Viz Prototype

Replicate the current process of the [FFIEC site](http://www.ffiec.gov/hmda/online_rpts.htm).

# Processing

The processing portion of the Aggregate and Disclosure reports is a python script that reads from the existing HMDA database to generate json files for each type of report. Thees files are stored in a directory structure that maps to the URL directly to the URL pattern (below).

# Presentation

The presentation layer is a Jekyll build that makes calls the json files created during the processing. In addition to the Jekyll templates the build also makes use of mustache templates to render the json responses.

The pages and the data are stored together within the Jekyll site. The folder structure looks like:
- aggregate/
	- index.md
	- states.json (the listing of all reporting states)
	- years.json (the years available to get reports)
	- 2013/
		- alabama/ (each state will have a folder)
			- index.md
			- msa-mds.json (the listing of all msa/mds in a state)
			- anniston-oxford/ (each msa/md will have a folder)
				- index.md
				- tables.json (the listing of all tables (reports) in an msa/md)
				- 3-1/ (each table will have a folder)
					- index.md
					- 3-1.json (the listing of the data to render the table)

This allows for a clean, RESTful pattern for each table, and for each piece of data along the entire path. You can get to the 3-1 aggregate table for the Anniston-Oxford MSA/MD in Alabama for 2013 by going to `aggregate/alabama/anniston-oxford/3-1/`. You can also get the json for that table at `aggregate/alabama/anniston-oxford/3-1/3-1.json`. In addition you can find out the MSA/MDs in Alabama by getting `aggregate/alabama/msa-mds.json`.
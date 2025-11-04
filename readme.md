# wdname2osm

Update Telugu names of villages with wikidata in an administrative area based on the corresponding Telugu labels in wikidata
using Qlever, Overpass Turbo, JOSM

## Description

Many places do not have local language labels. Even after adding Wikidata identifiers, updating local language labels is tedious, as it involves use of several queries involving Qlever(osm), Wikidata, Overpass Turbo and manipulating to identify the places requiring changes. This project aims to simplify the workflow, so that the only input is the boundary relation number and output is a OSM change file, that can be used to update OSM via JOSM

## Getting Started

### Dependencies

* Python 3 Jupyter notebook server
* Public API end point access to Qlever, OT, Wikidata servers


### Installing

* Just open the notebook file

### Executing program

* Identify relation number of administrative area (eg: district) to search for missing Telugu names
* Run the notebook 
* Examine the generated output files which start with r<relation_number> prefix.
* Examine .csv to see the Telugu names do not contain parenthesis. If you find any please update in Wikidata and run the script again
* Load .osc file in JOSM and upload to OSM


## Help

As the script uses federated queries, it is recommended to work at the district level administrative areas in order to avoid timeouts


## Authors

Contributors names and contact info

Arjuna Rao C with assistance from Chatgpt


## Version History


* 0.1
    * Initial Release; 4 November 2025

## License

This project is licensed under the [MIT] License - see the LICENSE.md file for details

## Acknowledgments

Inspiration, code snippets, etc.
* [Chatgpt](https://chatgpt.com)


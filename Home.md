# FAIR Epigraphy - ontology development
## Overview
FAIR Epigraphy aims to facilitate making epigraphic data available as Linked Open Data, using [RDF](https://www.w3.org/RDF/). Such an approach is neutral as regards the format and approach of any individual project, but assumes that it is possible to align and export data from a project as RDF, and then to combine it with data from other projects. Two elements are essential to such an approach:
* agreed standard terminology for the description of different types of data, i.e. vocabularies
* a conceptual model which describes how those different types of data relate to one another, i.e. an ontology

This wiki and its associated repository is intended to host the current development work for an epigraphic ontology. A separate repository hosts work on vocabularies ([FAIR Epigraphy vocabularies](https://github.com/FAIR-epigraphy/vocabularies)).

## Background
Preliminary work on an epigraphic ontology was undertaken by a group of volunteers, partly within the framework of [epigraphy.info](https://epigraphy.info/) meetings, and particularly at two dedicated workshops in London in 2017 ('[Open Epigraphic Data Unconference](https://currentepigraphy.org/2017/05/03/open-epigraphic-data-unconference-london-may-15-2017/)', and Oxford in November 2018.

This work was published online as:
Bodard et al. (2021). _Modeling Epigraphy with an Ontology_ (0.1). Zenodo. [https://doi.org/10.5281/zenodo.4639508](https://doi.org/10.5281/zenodo.4639508).

This draft ontology made use of CIDOC-CRM and the text-specific module of CIDOC which is under development as [CIDOC-CRMtex](https://www.cidoc-crm.org/crmtex/), developed by Francesca Murano, Achille Felicetti, Pavlos Fafalios. The original draft ontology used CRMtex version 1.0, but the latter has since been revised and somewhat modified ([version 2.0](https://www.cidoc-crm.org/crmtex/ModelVersion/version-2.0-0)).

This draft ontology has the following namespace: [https://w3id.org/epont/ontology/](https://www.google.com/url?q=https://w3id.org/epont/ontology/&sa=D&source=editors&ust=1616770310015000&usg=AOvVaw20nHOyQ-QOldCHZK03k8Fj) . The OWL file is available at: [https://github.com/PietroLiuzzo/epiont/blob/master/OWL/epont.owl](https://www.google.com/url?q=https://github.com/PietroLiuzzo/epiont/blob/master/OWL/epont.owl&sa=D&source=editors&ust=1616770310015000&usg=AOvVaw0aJUGiEMSHk7JTEb_4wmQn) ; it imports the following implementation of the CRMtex: [https://github.com/PietroLiuzzo/epiont/blob/master/OWL/crmtex.owl](https://www.google.com/url?q=https://github.com/PietroLiuzzo/epiont/blob/master/OWL/crmtex.owl&sa=D&source=editors&ust=1616770310016000&usg=AOvVaw2_PR6ubFVlJqFQfz-pcIuE).


These two OWL files are stored in Zenodo at: [https://zenodo.org/record/4444132#.YAISa8VKjRY](https://www.google.com/url?q=https://zenodo.org/record/4444132%23.YAISa8VKjRY&sa=D&source=editors&ust=1616770310017000&usg=AOvVaw0-1utOWJRA9sMDGy25C706).

The pilot epigraphic browser developed by FAIR Epigraphy at [browser.inscriptiones.org](https://browser.inscriptiones.org/) demonstrates the viability both of the approach and this draft ontology.

## Looking ahead
It is the aim of FAIR Epigraphy to build on this existing work, hosting, revising and further developing the draft ontology in collaboration with interested parties.
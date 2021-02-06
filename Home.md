CKAN is a powerful data management system that makes data accessible. And it is aimed at data publishers (national and regional governments, companies and organizations) wanting to make their data open and available. For our BTAA project, we do have some CKAN portals that publish some GIS datasets. Compared with DCAT, these CKAN portals update less frequently. Thus, we may run the harvest script **every three months**.

The **old version** of the harvest script, **_ckan.py_**, has to request and output the reports by portal. However, **this script** is able to loop over and request all portals at once, which will only create one `allNewItems_YYYYMM` for all portals’ new metadata and only one `allDeletedItems_YYYYMM` for all portals’ deleted resources.

Clone the repository on your local machine, find the repository directory, and check the necessary files/folders first:

- `harvest.ipynb`: the harvest script running in **Jupyter Notebook**

- `CKANportals.csv`: the csv file saving `url`, `provenance`, `spatial coverage` and `bounding box` for each portal

- `resource` folder: the directory storing resources list for each portal during regular re-accession. The latest one will be selected to compare with the up-to-date resources, and find the new created and deleted items.

- `report` folder: the directory storing output reports for all new created metadata and all deleted resource name.


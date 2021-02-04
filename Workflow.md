If you already have Anaconda's Jupyter Notebook installed, open terminal(MAC) and type in `jupyter notebook` to open the kernel. If not, you may go to the [Anaconda](https://docs.anaconda.com/anaconda/install/) website and install first. Find the directory for the repository on your local machine, and open the `harvest.ipynb`. The workflow for the harvest script can be broadly divided into 4 steps:

> ### Step 1:
> - Import python modules. Use `pip install <module_name>` to install a missing module if needed. (pic)
> - Auto-generate the current time in `YYYYMM` format.

> ### Step 2: 
> - Read from local `CKANportals.csv` and extract the `url`, `publisher`, `spatial coverage` and `bounding box` for each `portal`.

> ### Step 3:
> - Loop over each portal, collect the up-to-date resources.
> - Find the latest resource file from the `resource` folder
> - Compare the current one and the latest one, and get to know the new created items and deleted items.

> ### Step 4:
> - Request all new created items, and format metadata
> - Check the genre of resource. If it is neither 'Geospatial data' nor 'Aerial imagery', create a empty list for metadata

> ### Step 5:
> - Write a report for all new items' metadata
> - Write a report for all deleted resource names along with its portal

Once you finish running the script, make sure the output `reports` and `resource` files are created in the right directories. Make sure to commit these files on GitHub to better maintenance the ckan portal's regular re-accession.

Next, normalize the records for the `allNewItems_YYYYMM` spreadsheet manually. The steps are similar to DCAT metadata spreadsheet normalization, and the
 details can be found [here](https://github.com/BTAA-Geospatial-Data-Project/dcat-metadata/wiki/Step-2:-Normalize-and-augment-records-in-the-spreadsheet).
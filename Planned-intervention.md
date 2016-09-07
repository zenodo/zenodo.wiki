# Planned intervention, September 12, 02:00 07:00 UTC

On September 12, we are launching a major update of Zenodo. We expect around ~5 hours of downtime from 02:00 to 07:00 UTC due to data migration. 

### What will happen?
We will be launching the update on a brand new production system, after migrating all Zenodo data into it. We will take down https://zenodo.org for around 5 hours to perform the migration.

### Will it affect me?
We try to minimize the impact of the migration as much as possible by performing it during the least visited hours. 

During migration you will **not** be able to:

- Search, upload or otherwise browse Zenodo.
- Harvest Zenodo via OAI-PMH
- Use our REST API.
- Use our GitHub integration for automatic archiving of your GitHub repositories.

After migration:

- Both our REST API and OAI-PMH Harvesting API stay backward compatible.

### Can I see the new system in advance?
Yes, the new system is already running on https://sandbox.zenodo.org. Feel free to take the new system for a spin.

### I found an issue in the new system!
Please check if the issue has already been reported in our list of [Known Issues](https://github.com/zenodo/zenodo/labels/known_issues). If not, open an issue on our [GitHub repository] (https://github.com/zenodo/zenodo/issues/new), or please us an email on info@zenodo.org.

### What’s new?
We are really excited about sharing this new release, the culmination of more than 10 months of development, which marks a major milestone in enhancing Zenodo’s capabilities. Here are some of the features we are especially excited about:

* **Faster** - when searching, uploading a file or using the REST API, you’ll notice that the new Zenodo is an order of magnitude more responsive.
* **Better search** -  accuracy and speed have been significantly improved thanks to the brand new search backend powered by Elasticsearch, coupled with a new search user interface.
* **Big Data ready** - the current 2GB per file limit is removed, in favour of a 50GB per dataset limit (1). All thanks to our new storage backend powered by CERN EOS disk system which hosts more than 100 petabytes of High-Energy Physics data from the Large Hadron Collider (LHC). (1) Contact us If you need more than 50GB.
* **Horizon 2020 grant support** - you can now link your research with Horizon 2020 grants and have them automatically exported to OpenAIRE.
* **Improved GitHub integration** - you are now able to track each release - from the moment you click “Publish” in GitHub until the archived and DOI minted release appears in Zenodo. 
* **Powered by Invenio v3 - state-of-the-art digital repository** Zenodo is the first site to  launch on the upcoming Invenio v3 digital library framework, rebuilt from ground-up to support millions of publications and very large research datasets. Thanks to the new Invenio 3 architecture we will be able to increase our development speed in order to launch more high quality features and improvements in the future.

###  What’s up next?
This major release was just the beginning! Many exciting features are in the pipeline. Here’s a sneak peak:

- **Extended grant support** - we are extending our grants database with 600,000 more grants from funders such as National Science Foundation (US), Wellcome Trust (UK), Fundação para a Ciência e a Tecnologia (Portugal) and the Australian Research Council - all thanks to OpenAIRE’s ever growing grants database. 
- **Advanced search syntax** - through a rich search syntax you will be able to search on all metadata available in Zenodo.
- **Extended REST API** - search, files, uploads, grants, licenses and communities are some of the REST APIs which we will be launching during the autumn.
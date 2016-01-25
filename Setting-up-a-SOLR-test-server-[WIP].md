[Follow this tutorial, up to and including step 2.](https://www.digitalocean.com/community/tutorials/how-to-install-solr-5-2-1-on-ubuntu-14-04)


# Creating A Collection
1. Navigate to `/var/solr`
2. From here on out, you should do a `su - solr` so that any new files you create will be owned by `solr`. You should at least make sure all of the files within `/var/solr` are owned by `solr`, since the SOLR service itself is run by `solr`.
3. `mkdir corenamehere`, where `corenamehere` is your desired core name.
4. In `/var/solr/corenamehere`, do a `mkdir conf`
5. In the `conf` directory, create two files, `schema.xml` and `solrconfig.xml`. Use these to configure your core and define your schema.

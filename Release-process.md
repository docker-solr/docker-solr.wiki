Release Solr X.Y.Z
------------------

If this is a minor version release, then create a X.Y directory (copy from X.Y-1) and make changes as necessary. Here is an example: https://github.com/docker-solr/docker-solr/pull/336

If this is a bugfix release, then add the released version, 512SHA and release manager's PGP key to the X.Y directory's Dockerfiles. Also, update the TAGS file accordingly. Here is an example: https://github.com/docker-solr/docker-solr/pull/344

Testing
-------

Once the changes are ready, test it locally:

    tools/build_test_push.sh 8.6
    docker images

Once this passes, raise a PR.
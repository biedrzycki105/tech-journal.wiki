# Summary

# Demonstrations
## OS Query Client
## End to End use case

# Conclusion

# Build Documentation
* Prepare Rocky VM (web01)
* Install Osquery
  * Install yum-utils 
  * Obtain the GPG key and place it in the proper directory
    * `sudo curl -L https://pkg.osquery.io/rpm/GPG | tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery`
  * Add and enable the Osquery Repo
    * ```
      sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo
      sudo yum-config-manager --enable osquery-s3-rpm-repo
      ```
  * Install OSQuery from the repo
    * `sudo yum install osquery`
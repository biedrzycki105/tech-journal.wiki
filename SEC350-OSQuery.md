# Summary
### What is OSQuery
OSQuery essentially treats an operating system like it is a database of information. It uses SQL commands to allow users to query for information regarding their machine, such as OS version, information on disks installed on the system, file existence and locations, etc. OSQuery comes with pre-installed packs that come with their own rules to allow users to hit the ground running when implementing this into their own network. OSQuery comes in handy when using it in conjunction with a SIEM like Wazuh. This project demonstrates using OSQuery and Wazuh together to make a rule that 
* Sources
  * https://documentation.wazuh.com/4.3/user-manual/capabilities/osquery.html
  * https://documentation.wazuh.com/4.3/user-manual/user-administration/password-management.html
# Demonstrations
## OS Query Client
## End to End use case

# Conclusion
### Pros
### Cons
# Build Documentation
* Prepare Rocky VM (web01)
  * Install Osquery
    * Install yum-utils 
    * Obtain the GPG key and place it in the proper directory
      * ```
        sudo curl -LO https://pkg.osquery.io/rpm/GPG 
        mv ./GPG /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery
        ```
    * Add and enable the Osquery Repo
      * ```
        sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo
        sudo yum-config-manager --enable osquery-s3-rpm-repo
        ```
    * Install OSQuery from the repo
      * `sudo yum install osquery`
    * Use the default conf file provided by osquery
      * `sudo cp /opt/osquery/share/osquery/osquery.example.conf /etc/osquery/osquery.conf`
    * Enable and start osquery
      * ```
        sudo systemctl enable osqueryd
        sudo systemctl start osqueryd
        ```
  * In Wazuh, allow osquery integration in Settings > Modules
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/e6081e2a-7b36-43e4-9137-7bb8948e4645)
  * Automate osquery configuration for future agents by adding the wodle tag to the agent.conf file for the 'linux' group
    * ![image](https://github.com/biedrzycki105/tech-journal/assets/90063737/4839572a-401a-4220-93cf-66e5e22a9ac5)

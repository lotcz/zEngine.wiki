Jobs module helps in running predefined (cron) jobs.

cron job example:

    #!/bin/bash
    echo "$(date): " >> /var/log/belbin-clean.log
    wget "http://belbin.zavadil.eu/jobs?job=clean&security_token=<your security token>" -O ->> /var/log/belbin-clean.log
    echo "" >> /var/log/belbin-clean.log

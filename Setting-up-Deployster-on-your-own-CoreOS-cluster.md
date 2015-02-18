This is a short guide for setting up Deployster on your own CoreOS cluster.  This assumes that you've met all the requirements in the README and that you've got a CoreOS cluster setup and are a bit more familiar with how it works.  The setup is pretty simple after the requirements have been met, so this tutorial also walks you through some of the functionality so that you can try out Deployster on your cluster.

1. Using a unit file like this one (replacing `password` and `docker-hub-username`), run `fleetctl start deployster.service`

    ```
    [Unit]
    Description=Deployster
    After=docker.service

    [Service]
    TimeoutStartSec=0
    ExecStartPre=/usr/bin/docker pull bmorton/deployster
    ExecStartPre=-/usr/bin/docker rm -f deployster
    # For HTTPS, put your certificate and private key in /home/core/ssl and add:
    # `-v /home/core/ssl:/ssl` to docker options and `-cert=/ssl/server.crt -key=/ssl/server.key` to deployster options
    ExecStart=/usr/bin/docker run --name deployster -p 3000:3000 -v /var/run/docker.sock:/var/run/docker.sock -v /var/run/fleet.sock:/var/run/fleet.sock bmorton/deployster -password=DONTUSETHIS -docker-hub-username=mycompany
    ExecStop=/usr/bin/docker rm -f deployster
    ```

1. Start up a new service that is available on the Docker Hub Registry at mycompany/railsapp:9f88701 (username/service:version)

    ```ShellSession
    $ curl -XPOST http://localhost:3000/v1/services/railsapp/deploys -H "Content-Type: application/json" -d '{"deploy":{"version":"9f88701", "destroy_previous": false}}' -u deployster:DONTUSETHIS
    $ fleetctl list-units
    UNIT                        MACHINE                  ACTIVE  SUB
    railsapp-9f88701@1.service  8dcea1bd.../100.10.11.1  active  running
    ```

1. Run a custom task, like migrating the database, using the same conventions

    ```ShellSession
    $ curl -XPOST http://localhost:3000/v1/services/railsapp/tasks -H "Content-Type: application/json" -d '{"task":{"version":"7bdae1c", "command":"bundle exec rake db:migrate"}}' -u deployster:DONTUSETHIS
    == 20150118005051 CreateUsers: migrating =====================================
    -- create_table(:users)
       -> 0.0017s
    == 20150118005051 CreateUsers: migrated (0.0018s) ============================

    Exited (0)
    ```

1. Deploy an updated version while automatically destroying the previous version once the new one is online

    ```ShellSession
    $ curl -XPOST http://localhost:3000/v1/services/railsapp/deploys -H "Content-Type: application/json" -d '{"deploy":{"version":"7bdae1c", "destroy_previous": true}}' -u deployster:DONTUSETHIS
    $ fleetctl list-units
    UNIT                        MACHINE                  ACTIVE      SUB
    railsapp-7bdae1c@1.service  8dcea1bd.../100.10.11.1  activating  start-pre
    railsapp-9f88701@1.service  8dcea1bd.../100.10.11.1  active      running
    $ fleetctl list-units
    UNIT                        MACHINE                  ACTIVE  SUB
    railsapp-7bdae1c@1.service  8dcea1bd.../100.10.11.1  active  running
    ```

1. List units associated to a service

    ```ShellSession
    $ curl http://localhost:3000/v1/services/railsapp/units -u deployster:DONTUSETHIS
    {"units":[{"service":"railsapp","instance":"1","version":"7bdae1c","current_state":"launched","desired_state":"launched","machine_id":"8dcea1bd8c304e1bbe2c25dce526109c"}]}
    ```

1. Manually shutdown a version of a service

    ```ShellSession
    $ curl -XDELETE http://localhost:3000/v1/services/railsapp/deploys/7bdae1c -u deployster:DONTUSETHIS
    ```

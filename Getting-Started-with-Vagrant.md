Deployster provides a `Vagrantfile` for development and experimentation.  This page is a quick tutorial to get you familiar with Deployster and what it can do.  Follow the steps below to start a single CoreOS node using Vagrant and deploy a "hello world" app using Deployster!

1. Start the Vagrant machine with `vagrant up`
1. SSH into the machine with `vagrant ssh`
1. Deploy the hello-world service

  ```
  $ curl -vvv -u deployster:mmmhm -XPOST http://localhost:3000/v1/services/hello-world/deploys -H "Content-Type: application/json" -d '{"deploy":{"version":"ee0f771", "destroy_previous": false}}'
  ```

1. Running `fleetctl list-units` will show you the unit activating.  Since it needs to pull down a Docker image from the registry, it'll take a few minutes.  You can watch the progress of activation using `fleetctl journal -f hello-world-ee0f771@1.service`.

1. Once the service has booted and is in the "launched" state, we can start routing some traffic to it with Vulcand.

  ```
  $ etcdctl set /vulcand/hosts/hello.dev/locations/hello-world/path /
  $ etcdctl set /vulcand/hosts/hello.dev/locations/hello-world/upstream hello-world
  ```

1. Since Vulcand is routing all requests to "hello.dev" to our service, we can curl and pass along this host to see our application respond.

  ```
  $ curl -v -H "Host: hello.dev" http://172.17.8.100/
  ```

1. Now that we've got an initial version deployed and working, we can deploy a new version that replaces the currently running version.

  ```
  $ curl -vvv -u deployster:mmmhm -XPOST http://localhost:3000/v1/services/hello-world/deploys -H "Content-Type: application/json" -d '{"deploy":{"version":"0fbb804", "destroy_previous": true}}'
  ```

1. Again, running `fleetctl list-units` will show you the new unit activating and `fleetctl journal -f hello-world-0fbb804@1.service` will show you the log of what's happening with the activating unit.  Once the unit has launched, the old version will be destroyed and no longer appear when you run `fleetctl list-units`.

1. Once the deploy is complete and the old version has been destroyed, you can again curl the endpoint to see the new version's output.

  ```
  $ curl -v -H "Host: hello.dev" http://172.17.8.100/
  ```

Note that there was no downtime while this deploy took place because we had a brief moment where both versions were running and only killed off the older version after we confirmed the new service had completed launching.

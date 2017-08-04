By default, all mocli commands talk to Mobingi production API endpoints. You can use the `--endpoints=` flag under `login` command to target alternative endpoints.

```
$ mocli login --client-id=foo --client-secret=bar --endpoints=dev
$ mocli login --client-id=foo --client-secret=bar --endpoints=qa
```

#### Endpoints based on `--endpoints` option

`dev`

* https://apidev.mobingi.com
* https://dockereg2.labs.mobingi.com

`qa`

* https://apiqa.mobingi.com
* https://registry.mobingi.com

`prod` (default)

* https://api.mobingi.com
* https://registry.mobingi.com
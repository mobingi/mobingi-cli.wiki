By default, all mocli commands talks to Mobingi production API endpoints. You can use the `--runenv=dev|qa` option to target alternative endpoints.

```
$ mocli stack list --runenv=dev
$ mocli stack list --runenv=qa
```

#### Endpoints based on `--runenv` option

`dev`

* https://apidev.mobingi.com
* https://dockereg2.labs.mobingi.com

`qa`

* https://apiqa.mobingi.com
* https://registry.mobingi.com

`prod` (default)

* https://api.mobingi.com
* https://registry.mobingi.com
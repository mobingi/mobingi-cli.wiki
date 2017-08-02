By default, all mocli commands talk to Mobingi production API endpoints. You can use the `--runenv=dev|qa` option to target alternative endpoints.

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

_Note_: This doc needs to be updated based on [#7](https://github.com/mobingilabs/mocli/issues/7) issue.
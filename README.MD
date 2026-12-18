# MQTT Helper

[![N|Solid](https://cldup.com/dTxpPi9lDf.thumb.png)](https://github.com/SkycareOnskyHealth/mqtt)

[![Build Status](https://travis-ci.org/joemccann/dillinger.svg?branch=master)](https://github.com/SkycareOnskyHealth/mqtt)

MQTT parser helper.

## Getting Started!

> How to use
```
	prefix := "example"
	topic := "example/value"
	result, err := ParseTopic(prefix, topic)
	if err != nil || result == "" {
		t.Fatal("parse topic error")
	}
```

## Multi-Language Notification Helper

Generate short push / in-app notification messages across 12 languages (BCP 47):

```go
import (
	"github.com/SkycareOnskyHealth/mqtt"
	"github.com/SkycareOnskyHealth/rbac/model"
)

// Prepare notification message
msg := mqtt.PrepareNotificationMessage(model.BedSensorSOS, "vi-VN")
// Output: "Phát hiện cảnh báo SOS từ thiết bị OnSky. Vui lòng kiểm tra."
```

See the detailed integration guide at [docs/NOTIFICATION_GUIDE.md](docs/NOTIFICATION_GUIDE.md).

### Installation

Request handler requires [Go](https://golang.org/) v1.11+ to run.

Install the package.

```sh
$ go get github.com/SkycareOnskyHealth/mqtt
```

#### Kubernetes + Google Cloud

See [KUBERNETES.md](https://github.com/joemccann/dillinger/blob/master/KUBERNETES.md)


### Todos

 - Write MORE Tests
 - Add Night Mode

License
----

MIT
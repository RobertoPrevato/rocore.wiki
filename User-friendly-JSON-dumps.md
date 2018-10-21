`rocore` includes an user-friendly `json.JSONEncoder` class, handling these common objects:
* `datetime`
* `date`
* `time`
* `UUID`
* `bytes`
That cause a `TypeError` exception when using the default `JSONEncoder` class.

Example:
```python
from rocore.serialization import json

# a datetime is serialized in isoformat
data = json.dumps({'value': datetime(2016, 3, 26, 3, 0, 0)})
assert '{"value": "2016-03-26T03:00:00"}' == data

# bytes are first base64 URL safe encoded, then decoded into UTF8 strings
data = json.dumps({'value': b'Lorem ipsum dolor sit amet'})
assert '{"value": "TG9yZW0gaXBzdW0gZG9sb3Igc2l0IGFtZXQ="}' == data
```
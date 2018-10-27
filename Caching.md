`rocore` includes a basic in-memory cache implementation, supporting expiration of cached items and capped lists.

```python
from rocore.caching import Cache


def test_cache_item():
    cache = Cache()
    item = cache.get('cat')

    assert item is None

    cache.set('cat', 'Celine')
    item = cache.get('cat')

    assert 'Celine' == item.value
```

## Cache with max size
By default, an instance of `Cache` keeps at most 500 items, removing the oldest as new ones are cached.

```python
from rocore.caching import Cache

cache = Cache(max_size=1000)
```
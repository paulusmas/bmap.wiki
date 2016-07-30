# mpv::bmap::erase

```c++
size_t erase(const key_type& key);       (1)*
size_t erase(const value_type& value);   (2)*
iterator erase(iterator it);             (3) 
```

Removes specified elements from the container.

1. Removes the element (if one exists) with the key equivalent to key
2. Removes the element (if one exists) with the value equivalent to value
3. Removes the element at it

*) If the key and the value of the same type, the first are removed by key if it exists, else the removal occurs by value

## See also
[clear](https://github.com/paulusmas/bmap/wiki/mpv::bmap::erase) -- _clears the contents_


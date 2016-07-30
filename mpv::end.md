#mpv::end

```c++
iterator end();
const_iterator end() const;
```

Returns an iterator to the element following the last element of the container.
This element acts as a placeholder; attempting to access it results in undefined behavior.

## See also
[begin](https://github.com/paulusmas/bmap/wiki/mpv::map::begin#mpvmapbegin) -- _returns an iterator to the beginning_
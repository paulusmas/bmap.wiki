# mpv::bmap::insert

```c++
std::pair<iterator,bool> insert(const key_type& key, const value_type& value);
```

Inserts element into the container, if the container doesn't already contain an element with an equivalent key and value.

## Example
```c++
...
mpv::bmap<int,double> bm_dif; 
bm_dif.insert(10,20.4);
...
```
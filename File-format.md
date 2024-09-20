Each model used in WOTB is made up of two files: SCG and SC2; SCG files only contain geometry like index buffers and model vertices (coordinates, UVs etc...) whilst SC2 files contain scene and hierarchy data that ties it all together. Both formats are based upon a custom data structures called "Keyed archives" which encodes a JSON-like structure with key/value pairs but in binary form.

# Keyed archives
Keyed archives are JSON-like binary structures that can hold key/value pairs.
## Format
```c
struct KA
{
};
```

# SCG
Only stores geometry data.
## Format
```c
struct SCG
{
};
```

# SC2
Stores scene data but can also store geometry data and is usually paired with a matching SCG file (unless the SC2 already contains its own geometry).
## Format
```c
struct SC2
{
};
```
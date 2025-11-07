# Binary PLY Parser and Vertex Property Extractor

This repository contains a lightweight Python implementation for parsing and reading **binary PLY point cloud files**.  
It is designed to efficiently extract key vertex properties — such as 3D coordinates and color channels — from large PLY datasets without external dependencies like Open3D or Plyfile.

## ℹ️ Overview

The parser supports **binary little-endian PLY** format and directly decodes the vertex data using Python’s `struct` module.  
It is optimized for fast access and low memory overhead on large files (tested on ~2.5 million vertices).

Example header parsed from `scan.ply`:

```
ply
format binary_little_endian 1.0
element vertex 2525258
property float x
property float y
property float z
property uint index
property uchar scanner_id
property uint profile
property uint x_pos
property ushort red
property ushort green
property ushort blue
property ushort nir
end_header
```

The dataset used in this example is publicly available here:  
👉 [scan.ply – Google Drive](https://drive.google.com/file/d/1FXeoMWjzeF34GrVJ_iuawlvUlKDNeYc9/view?usp=drive_link)

## 🧩 Features

- Parses and validates **binary PLY headers**  
- Extracts:
  - Endianness (`<` or `>`)
  - Vertex count
  - Property names and types
  - Byte offset of the binary payload
- Reads vertex data directly from file (no temporary conversions)
- Selectively extracts only these properties:
  ```
  (x, y, z, red, green, blue, nir)
  ```
- Handles millions of vertices efficiently using memory-safe iteration

## 🚀 Usage

```python
verts = parse_ply_vertices_selected("scan.ply")
print(len(verts), "vertices")
print(verts[0])
# 2525258 vertices
# (45.5751, 1980.0, 94.6481, 322, 198, 160, 609)
```

Each tuple represents a single vertex:  
`(x, y, z, red, green, blue, nir)`

## 🛠️ Implementation Notes

- Supported PLY format: **binary_little_endian 1.0**  
- Unsupported: ASCII PLY and list properties (faces)  
- Uses only standard libraries (`struct`, `typing`, `io`)  
- Automatically determines property order and binary stride from the header  

## 📄 File Requirements

- Input must be a valid binary PLY containing an `element vertex` block.  
- Required vertex properties: `x, y, z, red, green, blue, nir`.  
- The file `scan.ply` used in this project can be downloaded from the link above.

## 👤 Contact

**Didem Doğan Başkaya**  
* **LinkedIn:** [in/didemdoganbaskaya](https://www.linkedin.com/in/didemdoganbaskaya)  
* **GitHub:** [Didemld](https://github.com/Didemld)

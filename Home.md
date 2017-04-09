# polyReorder
Maya tool for matching the vertex order of a mesh to that of a topologically identical mesh.

## Caveats
This tool is still in development. 
- UV data is not preserved.
- Normals are copied per-vertex, rather than per-face, per-vertex

## Description
The Poly Reorder tool simultaneously walks the topology of two meshes from topologically identical start positions, mapping the vertices to one another. It then rebuilds the target mesh so that it's the point orders match.

## Plugin Contents
### Tools

### Commands
- [polyReorder](https://github.com/yantor3d/polyReorder/wiki/Poly-Reorder-Command)

### Nodes
- [polyReorder](https://github.com/yantor3d/polyReorder/wiki/Poly-Reorder-Node)

#### Mesh File Format
```
// header: meta-information about the mesh, like the number of vertices and faces
header (u16) {
    n_vertex, n_faces, n_submeshes, material_size
}

// material name: array of <material_size> characters, it is null terminated 
material (char[]) {
    material_name
}

// [x, y, z] positional coordinates for each vertex
position (f32) {
    vx0, vy0, vz0, vx1, vy1, vz1, vx2, vy2, vz2...
}
// [x, y, z] positional coordinates for each vertex's normal
normal (f32) {
    nx0, ny0, nz0, nx1, ny1, nz1, nx2, ny2, nz2...
}

// [u, v] texture coordinates for each vertex
texcoord (f32[2]) {
    u0, v0, u1, v1, u2, v2...
}

// each face contains 3 indexes, corresponding to its 3 vertices
faces (u16[3]) {
    i0[0], i1[0], i2[0], i0[1], i1[1], i2[1], i0[2], i1[2], i2[2]...
}

// each sub-mesh consists of a starting vertex index (s) and the number of vertices (n)
submesh (u16[2]) {
    s0, n0, s1, n1, s2, n2...
}


// material ID for each sub-mesh
materials (u8) {
    m0, m1, m2...
}
```

#### Material File Format
```
// header: meta-information about the material: name length and the number of sub-materials
header (u16) {
    name_size, n_subMat
}

// material name: array of <n_subMat> chars
name (char[]) {
    name
}

// each sub-material contains one diffuse texture, whose name has <diffuse_size> chars
SubMat_1 {
    diffuse_size
    tex_diffuse
}

SubMat_N {...}
```
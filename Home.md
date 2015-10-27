Welcome to the WingEngine wiki!

# [A Link](http://github.com/rafarc/WingEngine)

[![Test img](https://upload.wikimedia.org/wikipedia/commons/f/fb/Dolphin_triangle_mesh.png)](https://github.com/rafarc/WingEngine)

WingEngine is a small, simple to use, and efficient data-oriented 3d game engine for Wii, developed in C++. This wiki page presents its features and some internal technical details.
The engine is built using the Wii Homebrew development tools: devkitpro-ppc and libogc.

## Table of contents

* [Overview](#overview)
* [Features](#features)
* [Architecture](#architecture)
* [3D Meshes](#3d-meshes)


## Overview

Introduction.


## Features

Features section:
* **Core**: Foundation (bitsquid)
For the core functionalities, we used the _Bitsquid Foundation_ library, it provides basic data structures like array, queue/stack, hash, string stream, and basic memory allocation.

* **Mesh Loading**: _Assimp_ is used for model loading, so all formats supported by it can be loaded. The engine uses a custom mesh data format, mesh formats outputted from assimp can be converted using the command-line tool [MeshConv](https://github.com/rafarc/MeshConv).


* **Material and Texture**: Currently, a simple material system is implemented. Materials can reference a diffuse texture, and contain sub-materials. The material system will be expanded to support more complex materials.


* **Asset Management**: The asset management component ensures that assets are loaded into memory only once, even if multiple instances of them exist in the game.


* **Entity Management**: Similar to the asset management, this component manages the game entities, and make sure unique entities are loaded into memory only once. The entity manager is implemented using _packed arrays_.


* **Scene Graph**: The scene graph enables hierarchies to be formed between game entities. The transform of the children are pre multipled by the parent's. It is important to note that in WingEngine, the "Scene Graph" is just a concept, it is not a monolithic class coupled to the other engine components.


* **Console**: A simple console provides a basic yet essential debugging functionality. 


* **Text Rendering**: WingEngine uses the FreeTypeGX library to render text. 


* **Camera Movement**: 


* **Skybox**: Basic skybox implementation. This component will be extended in the future, to allow animated skyboxes, and other types like skydome and skyplane.


* **Collision Detection**: Routines for collision detection between AABBs, OOBBs and spheres.


## Architecture

Architecture section


## 3D Meshes

3D Meshes section

Welcome to the gambitToCappuccino wiki!

# Short intro
I have been thinking for a while what should be the basic mesh generator for freeCappuccino, so I could adapt mesh reading part of the code to that file format.
What I concluded is that a format almost identical to the one used by OpenFOAM polyMesh would be best suited for present purpose. The freeCappuccino code uses face based data structure, it is unaware of the cell type which is used, so it can be of any (polyhedral) type. What it works with, even when computing geometric parameters of the mesh such as cell centroids and cell volumes are only face normal vectors (it is done using divergence theorem).

Also format similar to polyMesh would enable high compatibility with OpenFOAM, and exchange of files with CFD practitioners working with that code.

There are many mesh generation software out there. Somehow Gmsh caught my eye and it looks simple yet powerful enough for many applications. When I saw it has built in capability of exporting meshes in Gambit .neu format, I have decided that exactly .neu format will be the focal point of mesh converting effort. By doing this we will be able to easily use meshes created with two popular mesh generation software: Gambit and Gmsh.

# How it works
So we have a mesh in .neu format, what shall we do? 
Well as in many data formats for FEM, we cannot directly read info of neighbour cells that share a common face - which is needed for flux computation in Finite Volume Method (FVM). We need to use the info already provided, and that is cell connectivity info for each cell to find this information.

In _gambitToCappuccino_ we first extract the list of node indices for each face. If two cells share the same face this list of indices will be found again in dataset containing all faces of all cells. 

But how will we make a comparison?

In first step for every face we make an ascending list of given indices e.g.
```
...
17 154 789 0
123 14 256 0
578 26 189 0
...
```
becomes
```
...
0 17 154 789
0 14 123 256
0 26 189 578
...
```
Note, we had a triangular face, so the last index was 0. When the list of vertices was sorted it got into the first place. Because of that, when we compare two faces, we will always compare only indices 2,3 and 4. If these are matched - we have matching faces!

But instead that we do comparison of all faces straight away (O(n^2)) we do a _quicksort_ based on indices 2, 3 and 4 which produces the situation that the potential candidates for neighbours are right next to each other - so we make process less computationally complex and more efficient.
```
...
0 14 123 256 -> cell 123
0 14 123 256 -> cell 345
...
```
Here we conclude that cells 123 and 345 are neighboring cells!

They end up in _owner_ and _neighbour_ files, while the original unsorted face vertices list goes into _faces_ file, together with number denoting number of nodes in the face.

_owner_ file
```
...
123
...
```

_neighbour_ file
```
...
345
...
```
_faces_ file
```
...
3 123 14 256
...
```

# Running
To run the code first compile with ```make```, then call the code using ```./gambitToCappuccino```. We will be prompted to provide the name of the Gambit .neu mesh file. Type the name of the file, without the .neu extension.

**NOTE** You have to change the type of the boundaries in the _boundary_ file. Instead of numerical types, provide string descriptors for boundaries. Use types excepted by freeCappuccino code.

Have a lot of fun!

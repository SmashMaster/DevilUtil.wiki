    3 types: STATIC, MULTITEXURED, and ANIMATED
    STATIC: One material, static geometry.
    MULTITEXTURED: Four materials, static geometry.
    ANIMATED: One material, rigged w/ armature information. Up to 3 bones per vertex.

    DevilModel should be easily read by Java and loaded into OpenGL buffers. So it should store a vertex buffer in batched format, as well as an index buffer for each triangle.

    Stuff to store in vertex buffer for STATIC: 31250 vertices per MB
        Position, 3 floats. From MeshVertex.
        Normal, 3 floats. From MeshLoop.
        UV, 2 floats. From MeshUVLoop.
    Stuff to store in vertex buffer for MULTITEXTURED: 14705 vertices per MB
        Position, 3 floats. From MeshVertex.
        Normal, 3 floats. From MeshLoop.
        UV1-4, 8 floats. MeshUVLoop
        Color, 3 floats. MeshLoopColorLayer
    Stuff to store in vertex buffer for ANIMATED: 17857.14 vertices per MB
        Position, 3 floats. From MeshVertex.
        Normal, 3 floats. From MeshLoop.
        UV, 2 floats. From MeshUVLoop.
        Bone Indices, 3 ints. From MeshVertex.
        Bone Weights, 3 floats. From MeshVertex.

    The big problem we need to solve first is merging of identical loops and updating indices.
    
    ~~Generation with Blender Python~~
    
    class LoopVertex:
        *MeshLoop - corresponding loop
        *MeshPolygon - corresponding poly
        *List of LoopVertexPointer - index pointers to this

    class Triangle:
        *List of indices - vertex indices, length is 3.
        *MeshPolygon - corresponding poly
        *List of LoopVertexPointer - vertex pointers, length is 3.

    class LoopVertexPointer:
        *MeshLoop - loop

    Create list of lists of LoopVertex. Length is len(mesh.vertices)
    Fill LoopVertex list with empty lists.

    For each poly:
        For each loop in poly:
            Create a new LoopVertex object.
            Mark the LoopVertex with the loop.
            Mark the LoopVertex with the poly.
            Append the LoopVertex to the LoopVertex list, at the corresponding index.

    Create Triangle list.

    For each MeshTessFace:
        If quad: Split into two Triangle objects and append both to the triangle list.
        Else: Append Triangle to the list.

    For each Triangle:
        Use the LoopVertex list to find which poly corresponds to this triangle.
        Find which LoopVertex corresponds to each vertex and this triangle's poly.
        For each corresponding LoopVertex:
            Create a LoopVertexPointer for the LoopVertex
            Append the LoopVertexPointer to the Triangle's list.
            Append the LoopVertexPointer to the LoopVertex's LoopVertexPointer list

    For each list of LoopVertex:
        Create a new list of LoopVertex.
        For each LoopVertex in the old list:
            Check if the new list contains an identical LoopVertex to this one.
            If so:
                For each LoopVertexPointer of this:
                    Make pointer point to the identical LoopVertex
                    Add pointer to identical LoopVertex's list.
        Set the original list to the new list.

    NOW we can finally output the file.
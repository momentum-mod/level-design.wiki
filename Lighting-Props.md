This page lays out the process by which you can bake lightmaps onto props in Counter Strike Source or any other Source 2013 based game. The reason this is useful is to increase the fidelity of generated models to make them a more viable option for mappers. The main audience for this article are surf mappers who use propper to convert world brushes into models. Using this process you will be able to fix the propper models to be able to support lightmapping without doing any manual uv unwrapping. 

The reason propper models fail to when being lit is because propper relies on texture tiling when creating uv islands. This means the each of the islands are all separated and outside the actual texture region. In addition, propper will compile multiple materials into the model. This is impossible to lightmap since the only one texture is made while baking lightmaps. What we need to do is combine all of the textures into one such that each uv island is inside the texture region. There is a way to do this using Blender by: decompiling, baking a uv texture, and then recompiling. The tools you will need and ones that are suggested are:

1. [Propper](https://developer.valvesoftware.com/wiki/Propper) (generating models)
2. [Blender](https://www.blender.org/) (fixing uvs)
3. [Crowbar](https://developer.valvesoftware.com/wiki/Crowbar) (decompiling/compiling)
4. [vtfedit](https://developer.valvesoftware.com/wiki/VTFEdit) (vmt creation)

### Decompiling



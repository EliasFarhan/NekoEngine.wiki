**Please compile GenerateToolData in Release mode before anything!**

# Meta files
Each data asset will have a .meta file generated containing at least an uuid. Each data type has its specific json scheme validator in the validator/folder.
# Data types
## Texture
PNG/BMP/TGA/JPG images are converted to the KTX format using the basisu compression tool. The neko::gl::TextureManager only loads KTX textures by cheking in the meta the path of the KTX. Example:
```
// The following call will load data/sprites/wall.jpg.ktx by checking the ktx_path entry 
// in the meta file data/sprites/wall.jpg.meta
auto textureId = textureManager.LoadTexture("data/sprites/wall.jpg"); 
```
## Skybox
A skybox file is a simple jsopn file containing all the faces (left/right/top/bottom/front/back) textures paths to be able to put them in a single KTX cubemap file using basisu compression tool.
## Asset package
A pkg file is a simple json file containing an array of all the data files that needs to be packed in a single non compress zip file. In runtime, using physfs_wrapper's PhysFsFilesystem, it is then possible to load the data files directly from the archive.


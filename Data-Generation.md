**Please compile GenerateToolData in Release mode before anything!**
# Data Tool
## Basisu
Basisu is an open source texture compression tool by Binomial LLC. The unpack feature has been modified to export only one KTX file. Basisu can take as input PNG/BMP/TGA/JPG textures and will convert them in the intermediary basisu format. The basisu can then be exported to KTX format with several options depending on the channel count:
* 1 channel (GL_RED): BC4
* 2 channels (GL_RG): BC5
* 3 channels (GL_RGB): BC1, BC7, ETC1
* 4 channels (GL_RGBA): BC3, BC7, ETC2
## Validate JSON
Using valijson and nlohman json parser, Neko's validate_json tool is a simple command line tool taking two arguments (json to be validated path and validator path) and returns 0 if the json file is valid or 1 if is not the case.
## Image format
Using stb_image, Neko's image format is a simple command line tool taking one argument: the image path, and printing to stdout a json containing the channel count and the size of the image (pixel width and height).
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

